and Attention
This project is an Image Caption Generator that combines Convolutional Neural Networks (CNN) for image feature extraction, Long Short-Term Memory (LSTM) for sequential modeling, and an Attention Mechanism to enhance the focus on specific parts of the image during caption generation.

Introduction
Image Captioning is a challenging task that lies at the intersection of computer vision and natural language processing. This project implements an encoder-decoder framework:

Encoder: A pretrained CNN (e.g., VGG16, ResNet) to extract features from images.
Decoder: An LSTM network with an attention mechanism to generate captions word by word.