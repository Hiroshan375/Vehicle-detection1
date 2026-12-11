# YOLO11 + SAM 2.1 \| Vehicle Video Detection and Segmentation

## Project Overview

This project detects and segments vehicles in road traffic videos using
**YOLO11** and **Segment Anything Model 2.1 (SAM 2.1)**.

YOLO11 identifies vehicles and generates bounding boxes around them. SAM
2.1 uses those bounding boxes to generate segmentation masks. The masks
are overlaid on the original video frames with class-specific colours,
while labels and confidence scores are displayed.

The project is implemented in Python using Google Colab and OpenCV.

## Features

-   Upload a road traffic video for processing.
-   Read video information, including FPS, resolution, frame count, and
    duration.
-   Detect selected vehicle classes using YOLO11.
-   Generate vehicle segmentation masks using SAM 2.1.
-   Apply coloured overlays to segmented vehicles.
-   Display vehicle labels and detection confidence scores.
-   Preview the processed first frame.
-   Process the complete video frame by frame.
-   Export and download the processed MP4 video.

## Supported Vehicle Classes

The current notebook is configured to detect these COCO vehicle classes:

  Class ID   Vehicle
  ---------- ------------
  2          Car
  3          Motorcycle
  4          Truck
  5          Bus

**Note:** Three-wheelers are not included in the current configured
classes. They would require an appropriate detection class/model or a
custom-trained model.

## Technologies Used

-   **Python** -- Main programming language
-   **YOLO11 (Ultralytics)** -- Vehicle detection
-   **SAM 2.1** -- Instance segmentation using detection bounding boxes
-   **OpenCV** -- Video reading, frame processing, drawing, and video
    writing
-   **NumPy** -- Array and mask operations
-   **Matplotlib** -- Displaying the preview frame
-   **tqdm** -- Processing progress bar
-   **Google Colab** -- Notebook execution and file upload/download

## Models

The notebook loads the following pretrained model weights:

-   `yolo11n.pt` -- YOLO11 nano detection model
-   `sam2.1_b.pt` -- SAM 2.1 base model

Ultralytics may download the model weights automatically when they are
not already available in the runtime. Ensure that the runtime has
internet access for the initial download.

## Project Workflow

1.  **Install dependencies** -- Install Ultralytics and tqdm.
2.  **Import libraries** -- Load OpenCV, NumPy, Matplotlib, Ultralytics,
    and other required libraries.
3.  **Upload video** -- Upload the input road traffic video using Google
    Colab.
4.  **Read video information** -- Retrieve FPS, width, height, frame
    count, and duration.
5.  **Load models** -- Initialize YOLO11 and SAM 2.1.
6.  **Configure vehicle classes** -- Select the vehicle classes and
    confidence threshold (`0.25`).
7.  **Detect vehicles** -- YOLO11 detects vehicles in each frame and
    returns bounding boxes, class IDs, and confidence scores.
8.  **Segment vehicles** -- Pass the detected bounding boxes to SAM 2.1
    to generate segmentation masks.
9.  **Visualize results** -- Apply coloured mask overlays and draw
    bounding boxes and labels.
10. **Process the video** -- Process each frame and write the results to
    an MP4 output file.
11. **Download output** -- Download the processed video from Google
    Colab.

## Installation and Execution

### Requirements

-   Google account
-   Google Colab
-   Internet connection for installing packages and downloading model
    weights
-   A road traffic video file supported by OpenCV

### Run the Notebook

1.  Open the `.ipynb` notebook in Google Colab.

2.  Run the dependency installation cell:

    ``` python
    !pip install -q -U ultralytics tqdm
    ```

3.  Run the import and video upload cells.

4.  Upload your input traffic video.

5.  Run the video information and model-loading cells.

6.  Run the vehicle class configuration and `process_frame()` function
    cells.

7.  Run the preview cell to inspect the detection and segmentation
    result.

8.  Run the video-processing cell to process all frames.

9.  Run the final download cell to download the output video.

**Important:** Run the notebook cells in order. Processing speed depends
on video resolution, video length, hardware, and the selected models. A
GPU runtime is recommended.

## Output

The processed video is saved as:

``` text
yolo_sam2_vehicle_segmentation_output.mp4
```

The output contains: - Original video frames - Coloured segmentation
overlays for detected vehicles - Bounding boxes around detected
vehicles - Vehicle class labels - Detection confidence scores

## Configuration

The notebook uses the following default confidence threshold:

``` python
CONFIDENCE = 0.25
```

The configured vehicle classes and their colours are defined in
`VEHICLE_CLASSES` and `CLASS_COLOURS`. These can be modified to suit the
project requirements, provided the model supports the selected classes.

## Limitations

-   Detection is limited to the vehicle classes configured in the
    notebook.
-   Three-wheelers are not currently configured as a separate class.
-   Detection and segmentation quality depend on video quality,
    lighting, occlusion, and model performance.
-   Processing can be time-consuming for long or high-resolution videos.
-   The current implementation processes frames independently; it does
    not implement vehicle tracking or persistent IDs across frames.

## Future Improvements

-   Add three-wheeler detection using a suitable custom-trained model.
-   Implement vehicle tracking to maintain IDs across video frames.
-   Improve detection performance in crowded traffic and low-light
    conditions.
-   Add vehicle counting and traffic-flow analysis.
-   Optimize processing speed for longer videos.

## Project Structure

``` text
Vehicle-Video-Detection/
│
├── vehicle_video_detection.ipynb
└── README.md
```

## Acknowledgements

-   [Ultralytics YOLO](https://docs.ultralytics.com/)
-   [Meta Segment Anything Model
    2](https://github.com/facebookresearch/sam2)
-   [OpenCV](https://opencv.org/)
-   [Google Colab](https://colab.research.google.com/)

------------------------------------------------------------------------

**Project:** YOLO11 + SAM 2.1 Vehicle Video Detection and Segmentation
