# Quiz Game

A command-line trivia quiz game that tests your knowledge with multiple-choice questions. Answer questions and track your score!

## Features

- **Trivia Questions**: Multiple-choice format questions
- **Score Tracking**: Keep track of correct and incorrect answers
- **Question Bank**: Various questions on different topics
- **Simple Interface**: Easy-to-use command-line interaction
- **Immediate Feedback**: Know right away if you're correct
- **Final Score**: See your score when quiz is complete

## How to Play

1. **Run the game**: `python main.py`

2. **Answer questions**: Choose True or False for each question

3. **Track progress**: See your score increase

4. **Complete quiz**: Answer all questions and see final results

## File Structure

```
quiz-game/
├── main.py              # Game entry point
├── question_model.py    # Question class
├── data.py              # Question data
├── quiz_brain.py        # Quiz logic
├── __pycache__/
└── questions.json       # Question file (optional)
```

## Requirements

- Python 3.x

## Installation

No external packages needed!

## Game Components

### Question Model (`question_model.py`)

```python
class Question:
    def __init__(self, question_text, correct_answer):
        self.text = question_text
        self.answer = correct_answer
```

### Quiz Brain (`quiz_brain.py`)

```python
class QuizBrain:
    def __init__(self, question_list):
        self.question_number = 0
        self.score = 0
        self.question_list = question_list
    
    def still_has_questions(self):
        return self.question_number < len(self.question_list)
    
    def next_question(self):
        current_question = self.question_list[self.question_number]
        self.question_number += 1
        user_answer = input(f"Q.{self.question_number}: {current_question.text} (True/False): ")
        self.check_answer(user_answer, current_question.answer)
    
    def check_answer(self, user_answer, correct_answer):
        if user_answer.lower() == correct_answer.lower():
            self.score += 1
            print("You got it right!")
        else:
            print(f"That's wrong. The correct answer was: {correct_answer}")
        print(f"Your current score is: {self.score}/{self.question_number}")
```

### Main Game (`main.py`)

```python
from question_model import Question
from data import question_data
from quiz_brain import QuizBrain

question_bank = []

for question in question_data:
    question_text = question["question"]
    question_answer = question["correct_answer"]
    new_question = Question(question_text, question_answer)
    question_bank.append(new_question)

quiz = QuizBrain(question_bank)

while quiz.still_has_questions():
    quiz.next_question()

print(f"You've completed the quiz!")
print(f"Your final score was: {quiz.score}/{quiz.question_number}")
```

### Question Data (`data.py`)

```python
question_data = [
    {"question": "Paris is the capital of France", "correct_answer": "True"},
    {"question": "The Earth is flat", "correct_answer": "False"},
    {"question": "Python is a snake", "correct_answer": "True"},
    # ... more questions
]
```

## Question Data Format

JSON format:

```json
[
    {
        "question": "Is Python a programming language?",
        "correct_answer": "True"
    },
    {
        "question": "2+2 equals 5?",
        "correct_answer": "False"
    }
]
```

## Gameplay Example

```
Q.1: Is Paris the capital of France? (True/False): true
You got it right!
Your current score is: 1/1

Q.2: Is the Earth flat? (True/False): false
You got it right!
Your current score is: 2/2

Q.3: Do fish have gills? (True/False): true
You got it right!
Your current score is: 3/3

You've completed the quiz!
Your final score was: 3/3
```

## Sample Questions

```python
question_data = [
    {"question": "A slug's blood is green", "correct_answer": "True"},
    {"question": "The loudest animal is the Blue Whale", "correct_answer": "True"},
    {"question": "Cleopatra lived in the 20th century BC", "correct_answer": "False"},
    {"question": "The Great Wall of China has two million bricks", "correct_answer": "False"},
    {"question": "The Ketchup was sold in the market as medicine", "correct_answer": "True"},
    {"question": "The C programming language was invented by Dennis Ritchie", "correct_answer": "True"},
    {"question": "Popeye could not eat onions", "correct_answer": "False"},
    {"question": "Isaac Newton invented Calculus", "correct_answer": "True"},
    {"question": "Pearls dissolve in vinegar", "correct_answer": "True"},
    {"question": "A diamond will not dissolve in acid", "correct_answer": "True"},
]
```

## Enhancement Ideas

### 1. Difficulty Levels

```python
def select_difficulty():
    print("Choose difficulty: 1) Easy  2) Medium  3) Hard")
    return input("Enter choice (1-3): ")
```

### 2. Multiple Choice

```python
class QuestionMC(Question):
    def __init__(self, question_text, options, correct_answer):
        super().__init__(question_text, correct_answer)
        self.options = options
```

### 3. Scoring System

```python
def calculate_score(score, total, time_taken):
    percentage = (score / total) * 100
    # Bonus for speed
    if time_taken < 30:
        percentage += 10
    return percentage
```

### 4. Categories

```python
question_data = {
    "Science": [...],
    "History": [...],
    "Geography": [...],
}
```

### 5. Save Scores

```python
import json

def save_score(name, score):
    with open('scores.json', 'w') as f:
        json.dump({'name': name, 'score': score}, f)
```

### 6. Leaderboard

```python
def display_leaderboard():
    scores = load_scores()
    sorted_scores = sorted(scores, key=lambda x: x['score'], reverse=True)
    for rank, player in enumerate(sorted_scores[:10], 1):
        print(f"{rank}. {player['name']}: {player['score']}")
```

### 7. Timer

```python
import time

start_time = time.time()
# ... quiz logic ...
end_time = time.time()
time_taken = end_time - start_time
```

### 8. Hints

```python
class Question:
    def __init__(self, question_text, correct_answer, hint=None):
        self.text = question_text
        self.answer = correct_answer
        self.hint = hint
    
    def show_hint(self):
        if self.hint:
            print(f"Hint: {self.hint}")
```

## Game Statistics

```python
class QuizBrain:
    def __init__(self, question_list):
        # ... existing code ...
        self.correct_answers = []
        self.wrong_answers = []
    
    def show_statistics(self):
        percentage = (self.score / self.question_number) * 100
        print(f"Correct: {self.score}")
        print(f"Wrong: {self.question_number - self.score}")
        print(f"Percentage: {percentage:.1f}%")
```

## API Integration

Fetch questions from API:

```python
import requests

def get_questions_from_api(amount=10, category=None):
    url = f"https://opentdb.com/api.php?amount={amount}"
    if category:
        url += f"&category={category}"
    
    response = requests.get(url)
    data = response.json()
    return data['results']
```

## Difficulty Levels

```python
EASY_QUESTIONS = [...]
MEDIUM_QUESTIONS = [...]
HARD_QUESTIONS = [...]

difficulty = input("Choose: Easy (E), Medium (M), Hard (H): ").upper()
if difficulty == 'E':
    question_data = EASY_QUESTIONS
elif difficulty == 'M':
    question_data = MEDIUM_QUESTIONS
else:
    question_data = HARD_QUESTIONS
```

## Web Version

Convert to Flask:

```python
from flask import Flask, render_template, request, jsonify

app = Flask(__name__)
quiz = QuizBrain(question_bank)

@app.route('/quiz')
def quiz_page():
    return render_template('quiz.html')

@app.route('/api/question')
def get_question():
    if quiz.still_has_questions():
        q = quiz.question_list[quiz.question_number]
        return jsonify({'question': q.text})
    return jsonify({'error': 'Quiz completed'})

@app.route('/api/answer', methods=['POST'])
def submit_answer():
    answer = request.json['answer']
    quiz.check_answer(answer)
    return jsonify({'score': quiz.score})
```

## Testing

```python
def test_question():
    q = Question("Is Python great?", "True")
    assert q.text == "Is Python great?"
    assert q.answer == "True"

def test_quiz_brain():
    questions = [Question("Test?", "True")]
    quiz = QuizBrain(questions)
    assert quiz.still_has_questions() == True
```

## Performance Tips

1. **Load data efficiently**: Use JSON for large question banks
2. **Cache questions**: Don't reload from API repeatedly
3. **Randomize order**: Shuffle questions for variety
4. **Batch processing**: Load multiple questions at once

## Resources

- Open Trivia Database: <https://opentdb.com/>
- Python Quiz Games: <https://en.wikipedia.org/wiki/Quiz>
- Trivia Facts: <https://www.triviatab.com/>

## Popular Quiz Formats

1. **True/False**: Simple binary choice
2. **Multiple Choice**: 4-5 options
3. **Fill in Blank**: Type answer
4. **Matching**: Connect items
5. **Ordering**: Put in sequence

Challenge yourself! 🧠
