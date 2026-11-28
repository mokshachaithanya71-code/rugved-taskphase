Notes on each one

Simpsons CNN. Two conv layers and two fully connected layers, images resized to 64x64, 80/20 split of 3,026 images, 10 epochs. Training loss went from 1.12 to 0.17, so it may be overfitting a little. I haven't looked at per-character results yet.

Flood U-Net. U-Net with skip connections, 128x128 inputs, trained on only 200 image-mask pairs for 6 epochs. The loss barely moved (0.69 to 0.67), so it's undertrained. Pixel accuracy can hide a model that just predicts "not flooded", so next I want to add IoU or Dice and train for longer.

Ball tracking. Converts each frame to HSV, thresholds for green, cleans the mask with erode and dilate, takes the largest contour and finds its centre with image moments. The last 60 centres are kept in a deque and drawn as a trail. Known bug: when no ball is found in a frame, the window stops updating.

Penguin decision tree. Decision tree with max depth 4 on bill length, bill depth, flipper length and body mass, 80/20 split.

CO2 regression. Predicts CO2 emissions from engine size. Gradient descent is written by hand with a learning rate of 0.01, no sklearn.

Transformer. Multi-head attention and positional encoding written in PyTorch. Pretrained on WikiText-2 (test perplexity 162.8), then fine-tuned on AG News for four-class classification.

Practice scripts

The rugvedh/ and rugvedh1/ folders have the small Python exercises I did when I started (recursion, loops, and some pandas on IPL match data). They're not ML projects, they're just here for completeness.
