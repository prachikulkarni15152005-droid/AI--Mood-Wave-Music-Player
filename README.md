# AI Mood Wave Music Player 🎵

An AI-powered music recommendation system that detects facial emotions using **DeepFace** and **OpenCV** and recommends songs based on the user's detected mood and preferred language.

## 📌 Project Overview

Music can influence our emotions and improve our listening experience. The **AI Mood Wave Music Player** uses facial emotion recognition to identify a user's mood and recommend suitable songs.

The system captures an image through a webcam, analyzes facial expressions, detects the dominant emotion, and suggests songs based on the detected emotion and selected language.

## ✨ Features

- Facial emotion detection using DeepFace.
- Real-time webcam access using OpenCV.
- Mood-based music recommendations.
- Language-based song filtering.
- YouTube integration to play selected songs.
- Supports multiple emotions, including Happy, Sad, Angry, and Neutral.
- Includes songs in Hindi, English, Telugu, and Kannada.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Emotion Detection:** DeepFace
- **Computer Vision:** OpenCV
- **Data Handling:** Pandas
- **Music Playback:** YouTube links through Python Web Browser

## ⚙️ How It Works

1. The application accesses the user's webcam.
2. The user captures an image.
3. DeepFace analyzes the facial expression and identifies the dominant emotion.
4. The user selects their preferred language.
5. The application filters the music dataset based on emotion and language.
6. The user selects a recommended song.
7. The selected song opens on YouTube.

## 📸 Output Screenshots

The following screenshots demonstrate the working of the AI Mood Wave Music Player.

### 1. Angry Emotion Detection



### 2. Happy Emotion Detection

![Happy Emotion Detection](output/screenshot_happy.png)

### 3. Sad Emotion Detection

![Sad Emotion Detection](output/screenshot_sad.png)

### 4. Music Recommendation

![Music Recommendation](output/music_recommendation.png)

> Replace the sample image paths above with the exact filenames available in your `output/` folder. Remove any screenshot section for which you do not have an image.

## 📂 Project Structure

```text
AI-Mood-Wave-Music-Player/
│
├── diagram/
│   └── block_diagram.png
│
├── output/
│   ├── screenshotangry.png
│   └── [other output screenshots]
│
├── source_code/
│   └── [Python source files]
│
├── LICENSE
├── README.md
├── requirement.txt
├── mini_project_report.pdf
├── ieee published paper.pdf
└── iee indetail paper.docx
```

## 📋 Requirements

- Python 3.x
- Webcam
- Internet connection
- Required Python libraries

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/prachikulkarni15152005-droid/AI--Mood-Wave-Music-Player.git
```

### 2. Navigate to the Project Directory

```bash
cd AI--Mood-Wave-Music-Player
```

### 3. Install Dependencies

```bash
pip install -r requirement.txt
```

### 4. Run the Application

Navigate to the `source_code` folder and execute the main Python file.

```bash
cd source_code
python filename.py
```

Replace `filename.py` with the actual name of your main Python file.

## 🎯 Applications

- Personalized music recommendations.
- Emotion-aware music systems.
- Human-computer interaction.
- Mood-based entertainment applications.
- Exploring applications of facial emotion recognition.

## 🔮 Future Enhancements

- Develop a graphical user interface.
- Expand the music library.
- Improve emotion recognition and recommendation accuracy.
- Integrate additional music streaming platforms.
- Provide more personalized recommendations.

## 📚 Research and Publication

This project was presented at **ICETCAI 2026**, held on April 24–25, 2026, at Guru Nanak Dev Engineering College, Bidar.

The related journal publication is in **IJETCEAI**.

## 👩‍💻 Author

**Prachi Kulkarni**

B.E. Artificial Intelligence and Machine Learning

GitHub: [Prachi-data-analyst](https://github.com/prachikulkarni15152005-droid)

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
