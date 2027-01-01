# BrainBuilder Studio

Build a neural network, watch it learn, and trace the math behind a prediction. BrainBuilder Studio is an offline desktop app for students, educators, and anyone curious about neural networks. No coding, account, or separate Python installation is required.

## Download 0.1.21

| Platform | Package | How to start |
| --- | --- | --- |
| Windows 11 · x86-64 | [Standalone EXE](https://github.com/flybfree/BrainBuilder-Releases/releases/download/v0.1.21/BrainBuilder-0.1.21-windows-x86_64.exe) | Run the downloaded file directly. |
| Windows 11 · x86-64 | [Download Windows ZIP][windows] | Choose **Extract All**, then open `BrainBuilder.exe`. |
| Ubuntu 24.04 LTS · x86-64 | [Download Linux tar.gz][linux] | Extract the archive, then run `./BrainBuilder` from the extracted folder. |

**[Illustrated user manual (PDF)][manual]** · [Release notes and SHA-256 checksums][release] · [License](LICENSE.txt)

For ZIP and tar.gz downloads, keep the extracted folder together. All three packages include the manual, guided lessons, and 15 sample datasets. This desktop preview is unsigned on Windows. Automated checks ran on Windows Server 2025 and Ubuntu 24.04 with Xvfb; hands-on Windows 11 and clean-machine checks remain open.

## Explore a network

Why does XOR need a hidden layer? Try removing it, train the network, then compare the result with the four-neuron design below. Select a connection to inspect its weight, or a neuron to inspect its bias. Pause training and replay individual updates to see what changed. In Design, try ReLU for a hidden layer and compare its calculations with tanh.

![BrainBuilder in dark mode showing two XOR inputs connected to four hidden neurons and one output, with a selected weight in the inspector.](screenshots/xor-design.png)

## Make your first prediction

Can a network estimate a score from study time? Try the **Study hours** example with its default settings.

1. Choose **Explore built-in examples → Dataset library → Study hours → Open working copy**.
2. Open **Train**, choose **Fit table**, and wait for training to finish.
3. In **Evaluate → Current fit → Actual vs predicted**, select **Validation**. The dashed line represents perfect predictions. Select the point farthest from it to inspect the largest error.
4. Open **Predict → Current fit**, enter **5** for **Hours**, and choose **Predict**. The model should estimate a score of about **50.19**.

![Study hours validation chart in light mode showing five predicted scores, a regression line, and the calculation for one worksheet row.](screenshots/study-hours.png)

For another experiment, import your own CSV, choose the input and target columns, and compare training runs. Your data stays on your computer. Open **Help → User manual** for the full walkthrough.

## License and support

BrainBuilder Studio is free for personal use, education, and academic research under the [license agreement](LICENSE.txt). Commercial use requires prior written permission. [Report a problem or request permission](https://github.com/flybfree/BrainBuilder-Releases/issues). Issues are public, so leave out private data.

Copyright © 2026 flybfree. All rights reserved.

[windows]: https://github.com/flybfree/BrainBuilder-Releases/releases/download/v0.1.21/BrainBuilder-0.1.21-windows-x86_64.zip
[linux]: https://github.com/flybfree/BrainBuilder-Releases/releases/download/v0.1.21/BrainBuilder-0.1.21-ubuntu-x86_64.tar.gz
[manual]: https://github.com/flybfree/BrainBuilder-Releases/releases/download/v0.1.21/BrainBuilder-User-Manual.pdf
[release]: https://github.com/flybfree/BrainBuilder-Releases/releases/tag/v0.1.21
