# LearnMate AI: AI Learning Companion

Exam preparation from your own notes, syllabus and previous-year question papers (PYQs), powered by Gemini and retrieval-augmented generation (RAG).

## Features

- **Document processing:** reads PDFs, scans, handwritten notes and diagrams with Gemini Vision, with Tesseract OCR as a fallback
- **Chat:** answers from your notes with citations, and labels general-knowledge answers
- **Exam analysis:** classifies PYQs by topic, detects repeats and ranks topics
- **Exam notes:** topic-wise revision PDF
- **Quizzes:** multiple-choice and written practice with feedback
- **Progress:** topic mastery and estimated exam readiness
- **Planner:** daily study plan across multiple exams
- **Subjects:** a separate workspace for each course, saved in Google Drive

## Screenshots

### Chat
![Chat tab](chat.jpg)

### Quiz
![Quiz tab](quiz.jpg)

### Study planner
![Planning tab](planning.jpg)

## How it works

1. Upload notes, syllabus and PYQs.
2. Gemini reads the pages and organises questions by syllabus topic.
3. Notes are split into chunks, embedded and indexed with FAISS.
4. When the notes match a question well enough, the chat answers from them. Otherwise it can use general knowledge and says so.

## Tech stack

Python, Gemini API, FAISS, Gradio, Tesseract OCR, pdf2image, ReportLab, Google Colab, Google Drive

## Run it

1. Open `Learning_Companion.ipynb` in Google Colab.
2. Create a Gemini API key in Google AI Studio.
3. In Colab **Secrets**, add `LEARNMATEAI_MODEL_KEY`, `LEARNMATEAI_APP_USERNAME`, and `LEARNMATEAI_APP_PASSWORD`; allow notebook access for each. Use a unique app password with at least 16 characters.
4. Run all cells and allow the Google sign-in and Drive prompts.
5. Open the Gradio link and sign in with the app username and password from Colab Secrets.

The app has one owner-only login and uses that account for its workspace; the name entered in the app is only a display name. Set the app username to the key of an existing workspace to keep using its data. Anyone with the login credentials can access the Google Drive mounted by the notebook, so do not share them.

## Limitations

- The model can occasionally be overloaded
- Handwriting may be read incorrectly
- The Colab app link is temporary

## Author

Ayush Kumar ([Puransh2006](https://github.com/Puransh2006))

## License

This project is licensed under the [MIT License](LICENSE).
