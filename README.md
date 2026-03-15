# Exclap-ASCII-PLAYER
터미널&amp;CMD에서 즐기는 초고화질 아스키 아트 비디오 플레이어입니다.

# 🚀 ASCII Art Video Player (Global Edition)

> **High-performance, Multi-mode, and Ultra-vibrant ASCII Video Player for your Terminal.**

---

[ English ]

This is a state-of-the-art terminal video player that converts standard video files into stunning ASCII, Braille, and Color Art. Powered by 12-core parallel rendering and LZMA-compressed caching, it delivers a smooth 60FPS-like experience directly in your terminal.

## ✨ Key Features

*   **6 Rendering Engines**: Choose from Grayscale (Fast/Artistic/Dot/Film) or Color (True Color/8-bit).
*   **Ultimate Smoothness**: "Smart ANSI" optimization reduces data traffic by 50%, ensuring no jitter.
*   **Vibrancy Boost**: Enhanced HSV saturation for punchy, vivid colors on terminal screens.
*   **Cinematic Grayscale**: True 24-bit (R=G=B) half-block rendering for a film-like experience.
*   **Global Edition**: Automatic Language Detection (English/Korean) and `--lang` support.
*   **High Performance**: Automatic CPU core detection & parallel processing.
*   **Scroll Stabilizer**: Zero ghosting or screen flickering by reserving UI space.

## 🛠️ Installation

```bash
# Clone the repository
git clone https://github.com/your-repo/deathclap.git
cd deathclap

# Install dependencies
pip install -r requirements.txt
```

## 🚀 Usage

```bash
# Interactive mode (Start here!)
python ascii_player.py

# Force English mode
python ascii_player.py --lang en

# Use specific video and mode
python ascii_player.py -v my_video.mp4 --mode color
```

---

## 🇰🇷 한국어 사용 방법

**터미널에서 즐기는 초고화질 아스키 아트 비디오 플레이어입니다.**

### 핵심 기능

*   **6가지 렌더링 엔진**: 고속 텍스처부터 아티스틱 아스키, 초정밀 점자, 시네마틱 흑백, 트루 컬러까지 지원합니다.
*   **Smart ANSI 최적화**: 중복된 색상 코드를 제거하여 데이터 전송량을 혁신적으로 줄였습니다. 끊김 없는 부드러운 재생을 보장합니다.
*   **다국어 지원**: 시스템 언어를 자동으로 감지하며, `--lang` 옵션으로 수동 설정이 가능합니다.

### 설치 및 실행

```bash
# 의존성 설치
pip install -r requirements.txt

# 실행
python ascii_player.py
```


## 📜 License
This project is licensed under the MIT License.
