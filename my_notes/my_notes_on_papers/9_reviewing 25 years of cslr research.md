# 9. reviewing 25 years of cslr research

## Abstract

This survey article conducts a review of CSLR research, spanning the past 25 years.

A critical analysis of 126 studies is presented and organized into a taxonomy comprising seven critical dimensions: sign language, data acquisition, input modality, sign language cues, recognition techniques, utilized datasets, and overall performance.

## Introduction

Sign language recognition (SLR) involves the task of recognizing and interpreting gestures typically conveyed in videos or images.

The term ‘‘gloss’’ is used to describe the word label of the sign.

Finger-spelled signs are employed for alphabets, digits, and spelling names that lack equivalent signs and can be represented by images because they are usually involve no movement. 

Continuous SLR (CSLR) involves recognizing multiple consecutive signs in a video stream. CSLR is more complex, compared to isolated SLR, because the signs in the videos are unsegmented, with no clear pauses between them.

The remainder of this review is organized as follows: Section 2 provides a review of related surveys. Section 3 offers an overview of the CSLR task, encompassing discussions on its challenges, datasets, acquisition devices, modalities, and features. Section 4 presents a detailed review of CSLR frameworks. Section 5 summarizes and analyzes the findings of this survey. Finally, Section 6 concludes this study, highlighting open research issues and charting directions for future research.


## Related surveys

Contrary to previous surveys, this survey paper primarily focuses on CSLR. It also presents a taxonomy of various research directions.

In addition, it highlights the current gaps in the literature and suggests potential research directions.

The initial research yielded 306 papers, which were subsequently reduced to 126 after excluding isolated SLR papers, studies that do not focus on the SL recognition, such as SL translation and signs spotting, and studies not written in English.

## Continuios sign language recognition

### CLSR Challenges

1. The challenge to simantanuously capture manual and non manual cues, such as hand movements and facial expressions.
2. Signers may have their unique ways of performing the same sign
3. Movement epenthesis (non-sign sequence)
4. Co-articulation effect
5. CSLR needs to model dependencies among the sequence of signs
6. Using finger-spelled signs within a sign language sentence

### Datasets

SLR datasets can be categorized into isolated and continuous sign language datasets. Isolated sign datasets are
more common than continuous sign language datasets due of performing isolated signs is easier and does not require
significant sign language experience. 

There are a several datasets for CSLR, including both made in controlled environment and crowd-sourced real-life ones.

### Acquisition devices

#### Vision-based devices

The main device is camera. Also depth signal is used (MS Kinect).

#### Sensor-based devices

There are also bands and gloves. They are tend to be more accurate, but significantly expensive. Such approach was popular before 2017 year.

### Input modality

- RGB data from camera - a pribary source for CLSR now
- Skeleton (human pose) data. Can be aquired by sensors or from RGB singal by postprocessing. Popular models: MediaPipe, **Openpose**, MMpose.

Estimate human pose keypoints:
- as graph, then feed to Graph Convolutional Network
- as a 3D pose coordinates feed as raw data to model
- as a heatmap of keypoints
- first find a crop valuable parts (face and hands), then feed into vision-based model

### CSLR aprroaches

The approaches can be classified based on the feature extraction and learning techniques into two categories: traditional and DL-based approaches.

#### Traditional approaches

A feature is a number, or a set of numbers, that describes something in the video.

Hand-crafted features:

- Histogram of oriented graphs (HOG)
- Frequency-domain features
- Fourie descriptors

In continuous signing, one sign flows into the next. A signer can also perform the same movement quickly or slowly. The second group of methods helped systems interpret features across time

How to interpret features across time:
  - Hidden Markov Model (HMM)
  - Dynamic Time Warping (DTW)
  - Conditional Random Field (CRF)
  
Features describe what the camera sees, and sequence methods use those descriptions to interpret what happens over time.

#### DL-based approaches

After 2015, most CSLR researchers abandoned hand-crafted features and explored deep learning techniques for feature extraction.

Most used architectures are: 
- CNN-HMM
- CNN-RNN
- 3DCNN
- GCN
- Transformers network

##### CNN + HMM

Convolutional Neural Network + Hidden Markov Model.

The CNN learns to detect visual patterns in frames, such as handshapes. The HMM uses those clues and the probabilities of moving between hidden stages to find a likely sequence of signs.

##### CNN + RNN

Convolutional Neural Network + Recurrent Neural Network

Convolutional Neural Network + Recurrent Neural Network	The CNN describes what is visible. The RNN processes those descriptions in sequence, updating a learned memory as it goes. That memory is a set of numbers summarizing earlier frames.

##### 3DCNN

Three-Dimensional Convolutional Neural Network.

A 3D CNN examines small regions spanning width, height, and time. Its filters learn patterns across several neighboring frames together.

A filter can respond to fingers opening across several frames. This helps distinguish opening from closing, even when the hand passes through the same shape in both movements.

##### GCN

Graph Convolutional Network.

A graph is a set of points with connections between them. In a skeleton-based approach, points can represent joints such as the shoulder, elbow, and wrist. The GCN combines information from connected points.


##### Transformers network

A Transformer uses self-attention. For each moment, it learns how much weight to give other moments in the video when interpreting it. 

Think of self-attention as asking, “Which other moments in this video help me understand this moment?”

To interpret the hand near the face, the model can give weight to both the earlier upward movement and the later finger opening, even if the signer pauses between them.

