### These algorithms / papers have been implemented with Python
#### 1. [MTCNN](https://arxiv.org/abs/1604.02878) (GitHub repo: [https://github.com/ipazc/mtcnn/](https://github.com/ipazc/mtcnn/))

[Theory in this Wiki is referenced & reproduced from the Research paper]

**Brief:**  Pipeline of the cascaded framework includes three-stage multi-task deep convolutional networks. Firstly, candidate windows are produced through a fast Proposal Network (P-Net). After that, these candidates are refined in the next stage through a Refinement Network (R-Net). In the third stage,The Output Network (O-Net) produces final bounding box and facial landmarks position

P-Net, R-Net and O-Net implementation can be found as methods in class [NetworkFactory](https://github.com/ipazc/mtcnn/blob/master/mtcnn/network/factory.py)

(Caption: MTCNN parts from Research paper)
![MTCNN Classification](https://github.com/Dotmole/face-detection-algorithms/blob/master/python/creatives/mtcnndistribution.png)
