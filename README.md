# DeepLearning-Template-Matcher

A deep learning-based application for template matching using a graph-based keypoint matching approach. This tool allows users to efficiently locate a template object across multiple scene images, visualize matched regions, and explore affine transformations and orientation.

## Features

- **Load Template Image:** Easily select a template image for matching.
- **Load Scene Images:** Import a folder of scene images for batch processing.
- **Interactive Matching:** Execute template matching on each scene image with adjustable thresholds.
- **Visualize Matches:**
  - Highlight matched keypoints between template and scene.
  - Draw bounding boxes and centers for detected template regions.
  - Display orientation axes based on affine transformations.
- **Image Navigation:** Browse through multiple scene images with "Previous" and "Next" buttons.
- **Customizable Parameters:** Adjust matching threshold and RANSAC outlier filtering for improved accuracy.

## How It Works

1. Load a template image and a folder of scene images.
2. The system detects keypoints in both the template and scene images.
3. A graph-based deep learning model finds correspondences between the template and scene.
4. Outlier keypoints are removed using RANSAC to refine matches.
5. Affine transformation is estimated to determine the position and orientation of the template in the scene.
6. Visual overlays show:
   - Detected template region (bounding box)
   - Center and orientation axes
   - Keypoints of the matched region


## Demo

Watch the live demo of the GUI in action:

[![YouTube Demo](https://img.youtube.com/vi/dR3BgyuH4a4/0.jpg)](https://youtu.be/dR3BgyuH4a4)

Or open the link directly: [Demo Video](https://youtu.be/dR3BgyuH4a4)