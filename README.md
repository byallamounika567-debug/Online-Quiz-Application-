# Online-Quiz-Application
questions = [
    {
        "question": "Which language is used for AI?",
        "options": ["A. Python", "B. HTML", "C. CSS", "D. SQL"],
        "answer": "A"
    },
    {
        "question": "What does CPU stand for?",
        "options": [
            "A. Central Processing Unit",
            "B. Computer Personal Unit",
            "C. Central Program Utility",
            "D. Control Processing Unit"
        ],
        "answer": "A"
    },
    {
        "question": "Which is a database language?",
        "options": ["A. CSS", "B. SQL", "C. HTML", "D. C"],
        "answer": "B"
    },
    {
        "question": "Which company developed Python?",
        "options": [
            "A. Google",
            "B. Microsoft",
            "C. Python Software Foundation",
            "D. Apple"
        ],
        "answer": "C"
    },
    {
        "question": "Which symbol is used for comments in Python?",
        "options": ["A. //", "B. #", "C. /*", "D. &"],
        "answer": "B"
    }
]

score = 0

print("===== ONLINE QUIZ APPLICATION =====")

for i, q in enumerate(questions, 1):
    print("\nQuestion", i)
    print(q["question"])

    for option in q["options"]:
        print(option)

    answer = input("Enter your answer (A/B/C/D): ").upper()

    if answer == q["answer"]:
        print("Correct Answer!")
        score += 1
    else:
        print("Wrong Answer!")

print("\n===== QUIZ RESULT =====")
print("Total Questions:", len(questions))
print("Correct Answers:", score)
print("Wrong Answers:", len(questions) - score)
print("Your Score:", score, "/", len(questions))

percentage = (score / len(questions)) * 100
print("Percentage:", percentage, "%")

print("Thank you for participating!")
