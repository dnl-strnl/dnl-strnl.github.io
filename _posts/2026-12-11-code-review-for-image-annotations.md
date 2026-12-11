---
title: "Code Review for Image Annotations"
date: 2026-12-11
categories: blog
tags: [computer-vision, machine-learning, mlops, embeddings, projects]
---

Most annotation tools keep your labels in a database you never see. You draw polygons in a browser, and one day you export a file. Who changed what, when, and whether anyone reviewed the change is a question the tool may not be able to answer. Recently, I built an instance segmentation annotation tool around one simple principle: apply standard version control to annotations, and make every change a git commit.

What came out of it was a lightweight annotator that drops into any computer vision project, and a review process I didn't have to build. Labels are plain JSON on disk, in [COCO](https://cocodataset.org/#format-data) format, in a repository. History, blame, branching, review and rollback come from git instead of from features I would otherwise have had to write.

Annotation work arrives on a branch, gets viewed as a diff and is merged like any other change, which mattered more once labelling was outsourced and spread across several projects. And because every version of the labels is a commit, a trained model can point to the exact commit it learned from, so "what data trained this model" has a clearly traceable answer.

This post is a tour of the whole tool: the annotation canvas, the configuration, the git integration, the S3 and [DVC](https://dvc.org/) add-on for when the dataset outgrows a plain repository, and the two analysis modes that sit on top to help you annotate diverse image datasets quickly.

<figure>
  <img src="/assets/images/annotator/annotator-list.webp" alt="The image list: status counts, filters, collections and the git panel on the left, a thumbnail grid on the right" style="width: 100%;">
  <figcaption>The annotator, pointed at a slice of COCO val2017.</figcaption>
</figure>

## The repository is the database

The stack is a [FastAPI](https://fastapi.tiangolo.com/) backend and a [React](https://react.dev/) frontend that draws on a plain `<canvas>`. There is no database. The backend reads and writes a directory:

```
data/
├── project.json            # name, image sources, classes, model endpoints
├── annotations/            # one COCO JSON per image
│   ├── 000000139872.json
│   └── ...
├── collections/            # named sets of images
├── splits/                 # train/val/test assignments
├── images/                 # local image cache          (not committed)
├── thumbnails/             # 256px WebP previews        (not committed)
└── chroma/                 # embedding vectors          (not committed)
```

Each annotation file is a complete COCO document that happens to contain exactly one image, plus a few extra fields the tool layers in:

```json
{
  "images": [
    {
      "id": "0f67662a-…",
      "file_name": "000000139872.jpg",
      "width": 640, "height": 480,
      "s3_uri": "s3://my-images/val2017/000000139872.jpg" }
  ],
  "annotations": [
    { "id": 1, "category_id": 5, "category_name": "dog",
      "segmentation": [[349.7, 424.2, 334.5, 411.1, "…"]],
      "bbox": [66.8, 31.6, 414.6, 395.3], "area": 45531.7,
      "attributes": [{ "label": "size", "values": ["large"] },
                     { "label": "truncated", "values": ["no"] }] }
  ],
  "categories": [{ "id": 5, "name": "dog", "supercategory": "animal" }],
  "status": "audited",
  "last_modified": "2026-11-21T05:18:17",
  "last_modified_by": "dan"
}
```

The file is named after the image, and the image ID is a deterministic hash of the file name, so the same image gets the same ID on every machine. Because two people working on different images touch different files, they never produce a merge conflict. And because a save changes one small file, the diff in a pull request is the change to that one image and nothing else.

A repository of small JSON files does not scale forever. For larger projects there is a [DVC add-on](#s3-and-dvc-add-ons), covered below, that moves the JSON into object storage and leaves git a small pointer per file. That raises the ceiling without removing it: there is still one file per image and one commit per save, and a project with millions of images would be better served by a real database.

## Project configuration

A project is a name, one or more image locations, a list of classes, and up to four optional model endpoints. All of it lives in `project.json` and can be edited from the **Edit Project** screen.

<figure>
  <img src="/assets/images/annotator/annotator-project.webp" alt="The Edit Project form with fields for name, S3 URIs, description and four model endpoints" style="width: 100%;">
  <figcaption><strong>Edit Project</strong>. The four endpoint fields switch features on: leave one blank and its buttons stay disabled or hidden.</figcaption>
</figure>

The image location is one S3 URI per line, so a project can draw from several buckets. The endpoints are plain HTTP URLs, each for a different kind of model:

| Endpoint | What it turns on |
| :--- | :--- |
| Instance segmentation | Auto-annotate: detect, outline and classify everything in an image |
| SAM | Promptable masks from points, a box, or a text description |
| Image embedding | Similarity search, clustering, outliers, the **Instance Explorer**, leakage checks |
| Chat | A chat harness with image processing tools (still experimental) |

The tool ships no models of its own. It only knows the request and response shape of each endpoint, which means any server that speaks that shape will do.

### Classes and attributes

Classes are more than a name and a color. Each one can carry attribute groups: questions you answer about every object of that class. A group is either single-choice or multi-choice, and can be marked required.

<figure>
  <img src="/assets/images/annotator/annotator-categories.webp" alt="The category editor showing eight classes, each with a number hotkey, a color, a supercategory and attribute groups" style="width: 100%;">
  <figcaption>The class editor. Each class gets a number key, a color, an optional supercategory, and its own attribute groups.</figcaption>
</figure>

For the demo, every class has a required `size` group (small, medium, large) and an optional `truncated` group (yes, no). `truncated` is the flag PASCAL VOC uses for an object that runs off the edge of the image, so its outline covers only the part in frame. You can build the schema by hand in the editor, or drop a `schema.yaml` onto the project form:

```yaml
- name: dog
  supercategory: animal
  attributes:
    - name: size
      required: true
      values: [small, medium, large]
    - name: truncated
      values: [yes, no]
```

Only `name` is needed. A class with no `attributes` gets none, a group is optional unless it says `required: true`, and single-choice unless it says `multi_select: true`, so the shortest valid schema is a bare list of class names.

On import, classes are given number keys 1 to 9 in order, and attribute options are given letter keys, so the whole schema is keyboard-drivable from the first minute.

The remaining settings are environment variables, and none of them is required:

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DATA_DIR` | `./data` | Where the project lives |
| `EXPORT_DIR` | `./outputs` | Where server-side exports are written |
| `AWS_PROFILE` | unset | Credentials for reading the image buckets |
| `DVC_AWS_PROFILE` | unset | Credentials for the DVC remote |
| `S3_SYNC_INTERVAL` | `300` | Seconds between bucket scans |
| `THUMBNAIL_SIZE` | `256` | Thumbnail edge in pixels |
| `COMMIT_DEBOUNCE_SECONDS` | `1.5` | Quiet period before saves are committed |
| `DVC_AUTO_PUSH` | `true` | Push annotation data after each commit |
| `GIT_AUTO_PUSH` | `false` | Push the git branch after each commit |

## Image ingestion

On startup, and every five minutes after that, the backend lists each configured bucket for JPEG and PNG files. For every image it has not seen, it writes an empty annotation file with status `unannotated`. For an image that already has a file, it fills in missing metadata and leaves the annotations alone. That rule, never overwrite what a person drew, is what makes it safe to drop existing COCO labels into the folder before the first sync.

Image pixels are fetched lazily. A pool of background workers downloads images into a local cache and makes a 256<sup>2</sup>-pixel WebP thumbnail for each. If you open an image before the workers reach it, it is downloaded on the spot. The grid shows placeholders that fill in as thumbnails arrive, so a project with tens of thousands of images is usable seconds after you start it.

If you already have labels, `POST /api/import` takes a standard COCO file and splits it into per-image files. Images that already have a file are skipped unless you ask to overwrite.

## Annotation lifecycle

Every image has one of four statuses, which record who authored its labels and whether anyone has checked them:

- **<span class="status-unannotated">Unannotated</span>**: nothing drawn yet.
- **<span class="status-auto-annotated">Auto-annotated</span>**: a model provided the ground truth and no person has touched it.
- **<span class="status-annotated">Annotated</span>**: a person drew or edited it.
- **<span class="status-audited">Audited</span>**: a person reviewed it and signed off.

The colored dot on each card and the border around it show the status, and the number in the corner is how many objects the image holds. The sidebar filters by status. The toolbar searches by file name, sorts by name, status, object count or last-modified time, and switches between the grid and a sortable table.

Saving moves an image along on its own. The first save of an unannotated or auto-annotated image makes it <span class="status-annotated">Annotated</span>. Saving with nothing left on the canvas sends it back to <span class="status-unannotated">Unannotated</span>. <span class="status-audited">Audited</span> is the only status you set deliberately, and editing an audited image leaves it audited.

### Selecting, queueing, collecting

**Select** mode turns cards into checkboxes. Shift-click selects a range, and shortcut links select everything of one status.

<figure>
  <img src="/assets/images/annotator/annotator-select.webp" alt="Select mode with five images ticked and a bar offering Add to Queue, Add to Collection and Auto-annotate" style="width: 100%;">
  <figcaption><strong>Select</strong> mode. A selection can be queued for annotation, filed into a collection, or sent to the auto-annotate model in one batch.</figcaption>
</figure>

A selection can go three places. **Add to Queue** builds an ordered worklist, kept in your browser, and **Start Queue** then walks you through those images in order with the arrow keys. **Auto-annotate** sends every selected image to the instance segmentation endpoint. **Add to Collection** files them under a name.

A **collection** is a named set of images. Clicking one in the sidebar filters the list to it. You can create one from a selection, start it empty, or paste in a list of IDs or file names, with or without extensions.

<figure>
  <img src="/assets/images/annotator/annotator-collection-new.webp" alt="The New Collection dialog with a name, a color picker and a text box containing three pasted file names" style="width: 70%; display: block; margin-left: auto; margin-right: auto;">
  <figcaption>A collection from a pasted list. Whatever a collaborator sends you, IDs, file names or bare stems, resolves to images.</figcaption>
</figure>

Collections turn up again later. They can be exported on their own, and the **Split Manager** can pin a whole collection to one side of a train/eval split. Each bucket you sync also gets an automatic collection of its own, so "everything from that source" is always one click away.

## Annotation canvas

Opening an image gives you three columns: classes, attributes and the object list on the left, the image in the middle, and tools on the right.

<figure>
  <img src="/assets/images/annotator/annotator-draw-polygon.webp" alt="A polygon being drawn around a dog: 29 green points joined by lines, with a hint bar reading Enter or Click start to close" style="width: 100%;">
  <figcaption>The polygon tool mid-outline. The first point is the green one at the tail; clicking it again, or pressing Enter, closes the shape.</figcaption>
</figure>

There are two ways to draw. The **polygon** tool places a point per click, which suits objects with straight edges and gives you full control of the vertex count. The **pencil** tool traces: click once, move the mouse around the object without holding anything down, click again to close. Either way the result is a polygon, and the tool drops back to **Select** with the new object selected.

In **Select** mode, click an object to select it and drag any of its vertices to adjust the outline. Area and bounding box are recomputed when you let go. The mouse wheel zooms toward the cursor, from 10% to 1000%, and Alt-drag or the middle button pans from inside any tool.

Once an object is selected, its attribute groups appear on the left with the hotkey printed on each option.

<figure>
  <img src="/assets/images/annotator/annotator-attributes.webp" alt="The closed dog polygon selected, with the Attributes panel showing size set to large and truncated set to no" style="width: 100%;">
  <figcaption>The finished polygon with its attributes set. I pressed Shift+E and Shift+S; nothing here needed the mouse.</figcaption>
</figure>

The loop the keyboard is designed around goes: press a number to pick the class, draw, press Shift plus a letter for each attribute, press Enter. Enter means "done with this one" and puts you straight back in the polygon tool for the next object.

| Key | Action |
| :--- | :--- |
| `1` to `9` | Pick a class, or reassign the selected object |
| `P` / `D` / `V` | Polygon, pencil, select |
| `Space` | Toggle pan |
| `Enter` | Close the shape being drawn, or finish the selected object |
| `Esc` | Cancel the shape, or clear the selection |
| `Shift` + letter | Toggle an attribute option |
| `Delete` | Remove the selected object |
| `Ctrl/Cmd+Z` | Undo |
| `Ctrl/Cmd+S` | Save |
| `Ctrl/Cmd+A` | Toggle audited |
| `←` / `→` | Previous or next image |

The **Objects** list at the bottom left is the other way in. Each row shows the class, its attribute values, an eye icon to hide that polygon while you work on what is underneath, and a delete button. Shift-click a second row of the same class and both are selected, and an attribute you set then applies to all of them at once, which is the fast way to label a row of similar things. A Duplicate button clones the selected object with a small offset, for repeated shapes.

Saving is explicit. The **Save** button turns green when the canvas differs from what is on disk, and nothing is written until you press it. When an image is right, **Mark Audited** in the top bar signs it off, and **Needs Review** takes that back.

### Model augmentation

With a SAM endpoint configured, three more tools light up. **Point** takes left clicks for "this is the object" and right clicks for "this is not". **Box** takes a dragged rectangle. **Text** takes a description. You can combine them, press **Generate Mask**, and every contour that comes back becomes a polygon of the current class, unsaved, for you to accept or fix.

With an instance segmentation endpoint, the wand button annotates the whole image in one request. This one replaces whatever is on the image and marks it <span class="status-auto-annotated">Auto-annotated</span>, which is why that status exists: it is a to-do list of machine output nobody has checked. Predicted class names are matched to your schema loosely, ignoring case and punctuation, and a prediction that names an attribute option is filed as its parent class with that option set.

## Every save is a commit

This is the part the rest was built for. When you press Save, the backend writes the JSON file and returns straight away. Behind it, a single background worker collects saves and, once things have been quiet for a second and a half, stages the changed files and makes one commit.

The commit message says what happened:

```
Annotate 000000139872         first objects on an image
Update 000000139872           an edit to existing objects
Clear 000000139872            saved with nothing left
Audit 000000139872            signed off
Auto-annotate 000000139872    a model did it
Batch update 12 images        several saves in one quiet period
Batch audit 3 images          several sign-offs in one quiet period
```

The name in the **User** box at the top of the screen becomes the commit author. This is the real history of the demo project, straight from `git log`:

```
50f5f87 dan  Batch audit 3 images
de5e32f dan  Audit 000000139872
606ece9 dan  Annotate 000000139872
16044c7 dan  Set up annotation repo
```

The second and third lines are the dog from the screenshots above, newest first: signed off, then drawn. The panel at the bottom of the sidebar shows the current branch and the last ten commits, and refreshes after every save.

The single worker matters more than it looks. Git allows one writer to its index at a time, and an annotator saving quickly, or several of them, would otherwise collide. Funnelling every commit through one queue means saves never wait on git and git never sees two writers.

What you get from this is everything git already does. The history of one image is one command:

```bash
git log --oneline -- data/annotations/000000139872.json
```

A batch of risky relabelling can happen on a branch and be reviewed as a pull request, one small JSON diff per image. A bad afternoon can be reverted. The backend also exposes this over HTTP for scripting: per-image history, restoring an image to an earlier commit, and listing, creating and switching branches. The interface itself only shows status, since I do the rest from a terminal anyway.

If the data folder is not in a repository yet, the panel offers a single button, **Initialize Repository**, which sets one up with sensible ignore rules for the image cache and thumbnails.

## S3 and DVC add-ons

Plain git is comfortable up to a few thousand annotation files. Past that, the repository gets heavy and every clone drags the full history of every polygon with it. The add-on for that is [DVC](https://dvc.org/), which keeps the annotation files in object storage and leaves git holding a small pointer per file.

There is no switch for it. If `data/.dvc/` exists, the tool is in DVC mode and the save sequence changes:

1. The JSON is written, as before.
2. `dvc add` hashes it, stores a copy in the local DVC cache, and writes a pointer file beside it.
3. Git commits the pointer instead of the JSON.
4. `dvc push` uploads the data to the remote.
5. `git push` publishes the pointer, if you have turned that on.

The pointer is five lines:

```yaml
outs:
- md5: d4098bc247e2a70cb46e5e524b7c8945
  size: 10505
  hash: md5
  path: 000000139872.json
```

Git history now records which version of each image's labels was current at every commit, and the bytes live in a bucket. The order of the last two steps is deliberate: data goes up before the pointer that refers to it, so a collaborator who pulls a commit can always fetch what it points at.

Two flags set how hands-off this is. `DVC_AUTO_PUSH` is on by default and uploads after every commit. `GIT_AUTO_PUSH` is off by default and pushes the branch as well. With both on, an annotator never touches a terminal: they save, and the work is on the remote a few seconds later.

The image buckets and the DVC remote usually belong to different owners, a shared read-only bucket of images and a team bucket for labels, so they take separate credentials: `AWS_PROFILE` for reading images and `DVC_AWS_PROFILE` for the remote. By default the remote is a `dvc/` prefix in the image bucket, and `DVC_REMOTE` points it elsewhere.

Starting work on a machine is two commands, and a small `remote-sync` script wraps both directions:

```bash
git checkout my-branch
dvc pull                 # materialise the JSON files from the remote

uv run remote-sync pull  # the same pair, in one command
uv run remote-sync push  # dvc push, then git push
```

Rolling back one image is a git checkout of its pointer followed by `dvc checkout` to bring the matching data back. One thing surprises people: reverting does not delete anything from the bucket. DVC stores every pushed version by its content hash, and a revert only changes which pointer is current. Old versions stay until you garbage-collect them on purpose.

## Image embeddings

Set the image embedding endpoint and the tool starts treating the dataset as geometry. A background worker sends every image to the endpoint, stores the vectors in a local [Chroma](https://www.trychroma.com/) index under `data/chroma/`, and keeps up as new images arrive.

The endpoint contract is small enough to satisfy in a few lines. For this post I served [DINOv2](https://github.com/facebookresearch/dinov2) (the small variant) on a laptop CPU:

```python
@app.post("/predict")
def predict(body: dict):
    b64s = body.get("images") or [body["image"]]
    decode = lambda b: Image.open(io.BytesIO(base64.b64decode(b)))
    imgs = [decode(b).convert("RGB") for b in b64s]
    inputs = processor(images=imgs, return_tensors="pt")
    with torch.no_grad():
        out = model(**inputs).pooler_output
    return {"embeddings": torch.nn.functional.normalize(out, dim=-1).tolist()}
```

Three features in the image list use those vectors.

**Find similar.** Hover a card and click the similarity button, or drag a thumbnail onto the search box. The grid reorders by cosine similarity to that image.

<figure>
  <img src="/assets/images/annotator/annotator-similar.webp" alt="The grid reordered around an anchor image of parked bicycles, each card showing a similarity percentage" style="width: 100%;">
  <figcaption>Similar to the bicycles in the top-left. A motorbike, cyclists and a bench come first, then everything else by falling similarity.</figcaption>
</figure>

**Cluster.** K-means, DBSCAN or agglomerative clustering over the image vectors, with the usual parameters exposed. The result is a grouped view where each cluster can be selected whole, which is how you turn "all the beach photos" into a collection or an annotation queue without scrolling for them.

<figure>
  <img src="/assets/images/annotator/annotator-cluster.webp" alt="The image list grouped into clusters, each a collapsible row of thumbnails with a Select All button" style="width: 100%;">
  <figcaption>Five K-means clusters. The second leans toward water and the outdoors; the third is mostly pets.</figcaption>
</figure>

**Outliers.** Each image is scored by its average distance to its ten nearest neighbours, and the **Outliers** filter shows the loneliest ones first. Individual objects get a score too, from how far each sits from others of its class, and an image whose objects look unlike their classmates gets a warning badge. That badge is often a mislabel. One caveat from the demo: scores are relative to the embedding model, so the filter has no cut-off and simply lists the hundred highest-scoring images. On a set this small that is every image, so treat the ranking as meaningful and the count as not.

## Instance Explorer

The image-level tools answer "which images are alike". The **Instance Explorer** asks the more useful question for a segmentation dataset: which objects are alike, and do the labels agree?

For every annotated object, it crops the image to the object's bounding box with a little padding, blacks out everything outside the polygon, and embeds that cut-out. The vector describes the object alone, without its background. The cut-outs are then projected to two dimensions and drawn as a scatter plot in which every point is a tiny thumbnail of the object it stands for.

<figure>
  <img src="/assets/images/annotator/annotator-explorer.webp" alt="The Instance Explorer: a scatter plot of 162 object thumbnails ringed in class colors, with class filters on the left and distance tables on the right" style="width: 100%;">
  <figcaption>All 162 objects in the demo, laid out by UMAP. Ring color is the labelled class.</figcaption>
</figure>

The layout is [UMAP](https://umap-learn.readthedocs.io/) by default, a method that tries to keep similar items close together when squeezing many dimensions into two. The **Projection** menu switches to t-SNE or PCA and exposes their parameters. Zoom in and the thumbnails grow until you can read them.

<figure>
  <img src="/assets/images/annotator/annotator-explorer-zoom.webp" alt="A zoomed region of the scatter plot where individual cut-out people and benches are recognisable inside their colored rings" style="width: 80%; display: block; margin-left: auto; margin-right: auto;">
  <figcaption>Zoomed in. Each point is the masked cut-out itself, so a point in the wrong neighbourhood is recognisable before you click it.</figcaption>
</figure>

Clicking a point shows the object, its class and attributes, and a **Go to Image** button that opens it on the canvas. That is the loop: spot a bench sitting among the people, click it, jump to the image, fix the label.

The panels around the plot put numbers on what the image suggests:

- **Silhouette** is a single score for how cleanly the classes separate, from -1 to 1. The demo scores 0.09, which is low, as you would expect from 162 objects and a small general-purpose model.
- **Inter-class distances** lists the pairs of classes whose average embeddings sit closest. In the demo those are dog and person, then cat and dog. Close pairs are where a model, or an annotator, is most likely to confuse one for the other.
- **Cohesion**, on the **Classes** tab, measures how tightly each class clusters around its own centre. A class with low cohesion is either visually varied or is holding things that do not belong in it.
- **Color by** switches ring colors from class to cluster, or to the values of any attribute within one class, so you can see whether "large" and "small" dogs separate.

The **Cluster** menu re-groups the objects without looking at labels at all, using K-means, DBSCAN or agglomerative clustering. Comparing those groups with the labelled classes is a quick test of whether your taxonomy matches what the model sees.

<figure>
  <img src="/assets/images/annotator/annotator-explorer-clusters.webp" alt="The same scatter plot colored by five K-means clusters, with a summary of cluster sizes on the right" style="width: 100%;">
  <figcaption>The same objects colored by five unsupervised clusters. Where a cluster boundary cuts through a labelled class, the class is doing two jobs.</figcaption>
</figure>

The last tab is not about embeddings. **Issues** checks every annotation against the schema and lists each object that is missing a required attribute or carries a value the schema no longer contains.

<figure>
  <img src="/assets/images/annotator/annotator-explorer-issues.webp" alt="The Issues tab listing 40 annotations missing the required size attribute, with a Create Collection button" style="width: 100%;">
  <figcaption>Forty objects across fifteen images are missing the required <code>size</code> attribute. One button files those fifteen images into a collection to work through.</figcaption>
</figure>

Required attributes are deliberately not enforced when you save. Blocking a save because one field is blank costs more than it protects, so the tool lets the work through and makes the gaps cheap to find afterwards.

## Split Manager

Dividing a dataset into training, validation and test sets is usually a script somebody wrote once. The trouble with the script is that nobody can see what it did. The **Split Manager** makes a split a saved, inspectable object: three lists of image ids in a JSON file under `data/splits/`.

<figure>
  <img src="/assets/images/annotator/annotator-split-new.webp" alt="The New Dataset Split dialog with strategy cards, status chips for the image pool, three ratio sliders and a seed" style="width: 70%; display: block; margin-left: auto; margin-right: auto;">
  <figcaption>Creating a split. The image pool chips decide which statuses are eligible.</figcaption>
</figure>

There are three strategies. **Random** shuffles and slices. **Manual** starts empty. **Stratified**, the default, tries to make every subset representative, and it does so with a simple idea.

Each image gets a **signature**: the set of classes present in it, together with every attribute value on those classes. Two images with the same signature are interchangeable as far as coverage goes. The algorithm groups images by signature, deals with the rarest signatures first, and for each rare one asks which subset is currently missing the most of what that image contains, and sends it there. Common signatures are then divided by the ratios you asked for. A fixed seed makes the result reproducible.

The consequence shows in the demo. I asked for 70/15/15 and got this:

<figure>
  <img src="/assets/images/annotator/annotator-split-overview.webp" alt="The split overview: 48 images divided 22, 16 and 10, with per-class bars and a coverage ring for each subset" style="width: 100%;">
  <figcaption>Forty-eight images split 22 / 16 / 10. Every class appears in every subset, at the cost of the requested proportions.</figcaption>
</figure>

That is a long way from the request. The reason is that almost every image in a 48-image set has a signature nobody else shares, so nearly all of them are placed for coverage and almost none by ratio. The algorithm spends images on getting every class into validation and test before it cares about proportions. On a dataset of thousands, where signatures repeat, the proportions come out close. On a small one, this screen is how you find out.

The **Coverage** tab spells out what each subset lacks. Each subset gets a percentage: of all the classes and attribute values that occur anywhere in the split, how many occur here.

<figure>
  <img src="/assets/images/annotator/annotator-split-coverage.webp" alt="The coverage tab: train 93 percent, val 84, test 80, with the test row expanded to list nine missing attribute values" style="width: 100%;">
  <figcaption>Test covers all eight classes but is missing nine attribute values, such as a small bicycle and a large car. Any metric reported on "small bicycles" from this test set would be measuring nothing.</figcaption>
</figure>

### Instance leakage

A test set only means something if the model has not seen the answers. The **Leakage** tab looks for near-duplicates across the boundary: it compares every validation and test item against every training item by embedding similarity, both whole images and individual objects, and lists the pairs above a threshold you set.

<figure>
  <img src="/assets/images/annotator/annotator-split-leakage.webp" alt="The leakage scan at an 85 percent threshold showing one pair of black umbrella cut-outs, one from validation and one from training, at 88 percent similarity with a To Train button, and a collapsed second pair between test and training" style="width: 100%;">
  <figcaption>A planted leak. I moved one image across the boundary so that its black umbrella sits in validation opposite a similar one in training, and the scan pairs them at 88%. The button moves the evaluation image into train.</figcaption>
</figure>

The pair above is planted, and it is two different umbrellas, not one umbrella photographed twice. That is the scan working as intended: it nominates candidates, and a person decides which of them are leaks. The collapsed row beneath it is a second candidate, a test object paired with a training one at 86%. On real data, the same screen catches consecutive video frames, the same scene photographed twice, and the same object re-imaged, which are the cases that quietly inflate a test score.

Similarity is one kind of leak. The other is structural: images that share a source should not straddle the split, whether or not they look alike. The **Collections** tab handles that. It shows how each collection is currently spread across the three subsets and lets you send a whole collection to one side.

<figure>
  <img src="/assets/images/annotator/annotator-split-collections-confirm.webp" alt="A confirmation dialog for moving all twelve images of one collection into validation, with a checkbox to save a snapshot first" style="width: 70%; display: block; margin-left: auto; margin-right: auto;">
  <figcaption>Pinning a collection to validation. The move is hard to undo by hand, so a snapshot of the split is saved first by default.</figcaption>
</figure>

### Split lineage

A split's lineage is the record of which images went where, kept stable as the dataset changes around it. Images move only when a person moves them, new images are added without reshuffling the old ones, and a snapshot can keep a copy of the split before a sweeping change.

The **Images** tab is the manual override: browse one subset as thumbnails, optionally ordered so that similar images sit together, select some, and move them.

<figure>
  <img src="/assets/images/annotator/annotator-split-images.webp" alt="The training subset as a grid of thumbnails with three selected and buttons to move them to Val or Test" style="width: 100%;">
  <figcaption>The training subset. The colored edge under each thumbnail is the class of its first object.</figcaption>
</figure>

Datasets grow, and a split made last month does not include this month's images. The tool never reshuffles an existing split. It shows a banner counting the images that have arrived since, and offers three ways to place them: all into train, proportionally, or stratified by signature. Images already assigned stay where they are, which is what keeps a test set comparable from one month to the next.

**Export** writes the split to disk as three folders, each with a standard COCO file and, if you tick the box, copies of the images, ready to hand to a training job:

```
outputs/split_baseline-v1_2026-11-21-05-27-58/
├── train/annotations/coco_annotations.json
├── val/annotations/coco_annotations.json
└── test/annotations/coco_annotations.json
```

## Data export

Outside the **Split Manager** there are two more ways to export. The download button in the header merges every per-image file into one COCO JSON and hands it to your browser, for the whole project or for the selected collection. Right-clicking a collection offers a server-side export into the outputs folder, with the option to copy the images alongside so the folder is a self-contained dataset.

The exported files are standard COCO with two conveniences added: each annotation carries its class name as well as the id, and attributes come along as a list of label and values.

## Rough edges

It is a local tool for a person or a small team. There are no accounts and no permissions, and the **User** box is taken on trust. The security model is "runs on your machine, and git remembers who did what".

A tour that skipped these would be an advert:

- **Undo has no redo**, and saving is always explicit. Leaving an image with the arrow keys warns you about unsaved work; the other ways of leaving do not.
- **Object embeddings are computed once.** Editing a polygon does not refresh its vector in the **Instance Explorer**, so after a heavy relabelling pass the plot shows the past until the index is rebuilt.
- **Stratified splits trade ratios for coverage**, as the demo showed. That is the right trade for a rare-class dataset and a surprising one if you only wanted 70/15/15.
- **Push ordering is not the same as push safety.** Data is pushed before pointers, but a failed data push does not stop the pointer push that follows. Watch the logs when the network is bad.
- **The chat harness is unfinished.** The idea is to ask questions of the dataset in natural language and get back images, collections, or specific object instances. The pieces exist and are not yet connected end to end.

## Why it works

None of the individual parts is novel. Polygon editors exist, COCO is twelve years old, and git is older still. What made the tool worth building was refusing to put a database between them. One file per image means the annotation format, the storage format, the versioning unit and the review unit are all the same thing, and every later feature, collections, splits, embeddings, exports, turned out to be a small program built on top of that.

Ground truth labels are the part of a machine learning system that changes most quietly and matters most. We stopped merging code without review a long time ago. Labels deserve the same.

<small>Images are from the COCO 2017 validation set, restricted to those published under CC BY 2.0 and CC BY-SA 2.0 licences; COCO annotations are CC BY 4.0. Outlines and class overlays were added by the tool.</small>

<style>
.page__content table { width: fit-content; max-width: 100%; margin-left: auto; margin-right: auto; }
.status-unannotated { color: #94a3b8; }
.status-auto-annotated { color: #fb923c; }
.status-annotated { color: #60a5fa; }
.status-audited { color: #4ade80; }
</style>
