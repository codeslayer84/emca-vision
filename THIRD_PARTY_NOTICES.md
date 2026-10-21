# Third-party software in the EMCA Vision app

EMCA Vision itself is under the MIT licence (Jacob Davidsen and Lucas Paulsen, Aalborg University).
The app bundles other software, each under its own licence:

## FFmpeg 9.0.2 (GPL-3.0-or-later)

The app includes the `ffmpeg` program (built by Homebrew with libx264 and libx265, which makes it
GPL-3.0-or-later). EMCA Vision runs it as a separate program to read video and sound.

- Licence: GNU General Public License version 3 or later, https://www.gnu.org/licenses/gpl-3.0.html
- Corresponding source: https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz, built with Homebrew's
  ffmpeg formula: https://github.com/Homebrew/homebrew-core/blob/master/Formula/f/ffmpeg.rb
- On request we will also send the exact source and build files: contact the authors.

## Python packages and models

The app is built with Python and packages including PyTorch (BSD-3-Clause), NumPy and SciPy (BSD),
OpenCV (Apache-2.0), ONNX Runtime (MIT), rtmlib (Apache-2.0), faster-whisper and CTranslate2 (MIT),
sherpa-onnx (Apache-2.0), Transformers (Apache-2.0) and pywebview (BSD-3-Clause), and it vendors the
inference code of MuVAP (MIT) and OSNet (MIT).

The analysis models are not part of the app: they are downloaded on request from their publishers,
under their own licences (RTMW/RTMDet: Apache-2.0; OSNet: MIT; OWLv2 and CLIP: Apache-2.0 and MIT;
Whisper large-v3: MIT; pyannote segmentation 3.0: MIT; WeSpeaker: Apache-2.0; MuVAP: MIT; CPC: MIT).
