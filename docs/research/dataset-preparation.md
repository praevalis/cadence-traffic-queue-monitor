# Dataset Preparation

Bellevue 116th NE12th recordings are Cadence's primary source. Preserve their timing and record where they came from and how they were processed. Define what each camera region can observe. Keep related observations together when dividing data for training and evaluation so that evaluation does not reuse effectively the same examples. The source rationale and comparison are in [dataset selection](dataset-selection.md).

## Source Identity and Storage

Obtain Bellevue footage through the [city dataset documentation](https://github.com/City-of-Bellevue/TrafficVideoDataset), which links downloads by intersection. The 116th source folder is identified by `16coOR8PlNzvmUm1vsaYJVF_bAOQGySa8`. The Eastgate folder is `1cR1VwoAvEjFLRaUzeYph-bxx4LoM6pOH`.

| Material | Storage and Identity Requirements |
| --- | --- |
| Bellevue 116th | Preserve original filenames under `data/bellevue/116-ne12/`. Filenames such as `Bellevue_116th_NE12th__2017-09-10_19-08-25.mp4` identify recordings. Their clock timezone must not be assumed. |
| Other camera footage | Keep each camera's source identity distinct. An Eastgate recording is not extra temporal coverage of 116th. |
| AAU RainSnow | Use the official Kaggle identifier `aalborguniversity/aau-rainsnow`. Paths follow `data/aau-rainsnow/<scene>/<sequence>/cam1.mkv` for RGB and `cam2.mkv` for thermal. |
| Derived inspection material | Store generated metadata, contact sheets, and audit records under `data/inspection/`. Keep source video and derived images outside versioned prose documentation. |

Keep a manifest listing every recording. Include its source identifier, original filename, byte size, and SHA-256 content hash, which identifies files with identical contents. Record measured duration, resolution, codec, frame count, frame-rate metadata, and timing checks. Preserve source terms and attribution with the manifest. Identify which recordings each annotation file and camera configuration version describes.

Keep originals unchanged. Save crops, sampled frames, re-encoded previews, and other transformed files separately. Record the transformation settings and map the output back to source frames and timestamps. An hourly-looking filename does not establish recording duration or continuity.

## Timing and Continuity

Use presentation timestamps, which specify when frames should appear, to measure elapsed time. Do not derive Bellevue timing solely from frame number divided by nominal 30 FPS. Check frame timestamps and verify that the video decodes. Inspect sequences for freezes, cuts, and camera movement. Successful decoding does not prove that every moment was captured.

The recording `Bellevue_116th_NE12th__2017-09-10_19-08-25.mp4` has 107,117 decoded frames, nominal 30 FPS, average approximately 29.755 FPS, and duration 3,599.980 seconds. Material presentation-time gaps include:

| Last Observation Before Gap | Next Observation | Gap |
| --- | --- | --- |
| 00:52.335 | 00:56.501 | 4.167 s |
| 04:05.673 | 04:09.573 | 3.900 s |
| 55:33.274 | 55:38.507 | 5.233 s |
| 56:07.608 | 56:09.441 | 1.833 s |
| 58:00.344 | 58:12.111 | 11.767 s |

Mark missing observations explicitly. Do not assume that a vehicle remained stopped, a queue continued, or a track stayed valid across a gap. Use segment boundaries and unknown states to prevent old tracking state from being treated as fresh evidence. A threshold used to inspect frame spacing does not automatically define acceptable gaps in the product.

Frame extraction must record the actual decoded presentation time as well as the requested seek time. A request inside a gap can return a later frame. Requesting 00:53 in the recording above returns approximately 00:56.501. Do not label such a frame as an observation at the requested time. Keep elapsed video time separate from verified capture time. Prerecorded data cannot establish live capture-to-result delay.

## Image Preprocessing and Camera Configuration

Use RGB color footage as the camera input. Preserve aspect ratio and record resizing, padding, cropping, color conversion, and any lens correction. Apply the same coordinate transformations to annotations, approach polygons, boxes, and overlays. Record preprocessing changes and use a compatible camera configuration.

Each camera configuration must meet these requirements:

- Identify the camera and applicable recordings. Record the reference image dimensions and configuration version.
- Include approach polygons and their visible upstream and downstream boundaries. Describe their relationship to the stop line.
- Mark areas excluded because of parked vehicles, foreground hardware, overlays, or unreliable visibility.
- Define coordinate transformations between source images and processed images.
- Record motion-rule parameters and any geometric calibration they depend on.

Check landmark alignment before reusing polygons across recordings. Camera movement or a different crop can invalidate configuration even when the intersection name is unchanged. Wide-angle lens distortion and perspective make the same physical movement cover different pixel distances across the scene. Account for position when choosing motion thresholds. Report counts within the configured visible region and mark partly observed or unknown queue extents explicitly.

Signal color alone is not a queue label. Lane-to-signal correspondence, turning vehicles, slow movement, occlusion, and partially visible vehicles require explicit annotation rules. Do not report physical speeds or queue lengths in meters without verified road-plane calibration. RainSnow's RGB-to-thermal registration files do not establish that metric calibration.

## Labels and Related Observations

Bellevue source videos do not supply verified Cadence queue labels. External model-generated detections must not be treated as independent ground truth.

RainSnow's RGB and thermal JSON files each contain 2,198 image records and 13,297 object annotations. They label vehicles and other road users in sampled frames with bounding boxes and outlines. They do not establish vehicle identities across time or provide queue membership, duration, or alert labels. Establish the mapping between sampled PNG frame indices and video timestamps before reusing annotations. The RGB streams have a 0.100-second presentation start offset. Per-annotation IDs and `original_grayscale_value` must not be assumed to identify a vehicle across time.

Identify duplicates by content hash rather than path or filename alone. The nested RainSnow `aaurainsnow/` tree can duplicate the outer scene videos. Paired RGB and thermal streams observe the same traffic. Copying a Bellevue file into a camera-specific folder does not add coverage. Keep related observations together in data splits.

## Split and Publication Requirements

Split by recording or sufficiently separated temporal blocks, with explicit recording IDs, time windows, roles, and condition coverage. Keep development and training, monitoring calibration, and final evaluation distinct. Avoid random frame splits and overlapping or adjacent snippets that expose effectively the same observations on both sides of a split. A single date cycle does not establish generalization across independent days.

Keep final evaluation footage out of repeated model tuning. Labels selected only from incidents cannot establish overall accuracy. Record the sampling method, reviewed conditions, and sample size. Record versions of monitoring references, labels, and preprocessing with reported results.

Bellevue's research-use statement does not establish general raw-video redistribution or public-demo permission. RainSnow's source card and downloaded annotation JSON carry different Creative Commons notices, CC BY 4.0 and CC BY-SA 4.0 respectively. Establish the applicable terms for each component before publishing source excerpts or derived labels. Do not place source imagery in public repository documentation merely because it can be downloaded freely.
