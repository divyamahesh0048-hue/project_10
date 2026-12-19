# Resume AI Chatbot

## Project Description

Resume AI Chatbot is a Python-based application that answers questions about a resume. It extracts information from the resume text and provides relevant answers based on the user's questions.

The chatbot uses Natural Language Processing (NLP) techniques to identify relevant information and respond to queries.

## Objective

To develop a simple and intelligent chatbot that allows users to interact with resume information through natural language questions.

## Technologies Used

- Python
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity
- Regular Expressions (RE)

## Key Features

- Extracts information from resume text.
- Identifies the candidate's name.
- Finds email and phone number details.
- Retrieves LinkedIn and GitHub links.
- Searches for relevant resume information.
- Answers questions using TF-IDF and Cosine Similarity.
- Supports continuous question-and-answer interaction.
- Stops the chatbot when the user enters `quit` or `exit`.

## Working Process

1. Enter the resume information into the Python program.
2. The program separates the resume into text sections.
3. TF-IDF converts the text into numerical features.
4. Cosine Similarity compares the user's question with resume sections.
5. The chatbot identifies the most relevant information.
6. It displays the answer to the user.

## Installation

Install the required libraries:

    pip install scikit-learn

## How to Run

1. Open Google Colab or VS Code.
2. Copy the Python program.
3. Paste your resume information into `RESUME_TEXT`.
4. Run the program.
5. Enter questions about the resume.
6. Type `quit` or `exit` to stop the chatbot.

## Sample Questions

- Who is Divya?
- What are the technical skills?
- What is the educational qualification?
- What projects are mentioned?
- What is the email address?
- What is the work experience?

## Expected Output

    ===================================
             RESUME CHATBOT
    ===================================

    Ask any question about the resume.
    Type 'quit' to stop.

    Enter your question: Who is Divya?

    Answer: The resume belongs to Divya S.

    Enter your question: What are the skills?

    Answer: Python, SQL, Pandas, Machine Learning, Power BI.

    Enter your question: quit

    Goodbye!

## Conclusion

The Resume AI Chatbot provides a simple way to access resume information through natural language questions. It uses TF-IDF and Cosine Similarity to retrieve relevant information and generate responses.

## Future Enhancements

- Add PDF resume upload functionality.
- Integrate Gemini AI for advanced answers.
- Develop a web-based chatbot interface.
- Support multiple resume formats.
- Improve question understanding and answer accuracy.
