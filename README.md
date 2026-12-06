
#include <stdio.h>
#include <string.h>

#define MAX_Q 50
#define MAX_STUDENTS 50
#define MAX_STACK 100

// 1. ARRAY STRUCTURES: Question Paper & Student Records
struct Question {
    int id;
    char text[200];
    char options[4][100];
    int correctOption; // 1 to 4
};

struct Student {
    int rollNo;
    char name[50];
    int score;
    int rank;
};

// 2. STACK STRUCTURE (LIFO) for Question Navigation & Undo Response
struct Stack {
    int data[MAX_STACK];
    int top;
};

void initStack(struct Stack *s) {
    s->top = -1;
}

int isEmpty(struct Stack *s) {
    return s->top == -1;
}

int isFull(struct Stack *s) {
    return s->top == MAX_STACK - 1;
}

void push(struct Stack *s, int val) {
    if (!isFull(s)) {
        s->data[++(s->top)] = val;
    }
}

int pop(struct Stack *s) {
    if (!isEmpty(s)) {
        return s->data[(s->top)--];
    }
    return -1;
}

// Global Arrays
struct Question qBank[MAX_Q];
int qCount = 0;

struct Student records[MAX_STUDENTS];
int sCount = 0;

// Preload sample questions
void loadDefaultQuestions() {
    qBank[0] = (struct Question){1, "Which data structure follows LIFO?", {"Queue", "Stack", "Array", "Graph"}, 2};
    qBank[1] = (struct Question){2, "Time complexity of Binary Search is?", {"O(n)", "O(n^2)", "O(log n)", "O(1)"}, 3};
    qBank[2] = (struct Question){3, "Which sorting algorithm repeatedly swaps adjacent elements?", {"Bubble Sort", "Merge Sort", "Quick Sort", "Heap Sort"}, 1};
    qCount = 3;
}

// Admin: Add Question to Array
void addQuestion() {
    if (qCount >= MAX_Q) {
        printf("Question bank is full!\n");
        return;
    }
    struct Question q;
    q.id = qCount + 1;
    getchar(); // Clear newline
    printf("Enter Question: ");
    fgets(q.text, sizeof(q.text), stdin);
    q.text[strcspn(q.text, "\n")] = 0;

    for (int i = 0; i < 4; i++) {
        printf("Option %d: ", i + 1);
        fgets(q.options[i], sizeof(q.options[i]), stdin);
        q.options[i][strcspn(q.options[i], "\n")] = 0;
    }
    printf("Correct Option (1-4): ");
    scanf("%d", &q.correctOption);

    qBank[qCount++] = q;
    printf("Question added successfully!\n");
}

// Student: Take Exam using Array + Stack (Navigation & Undo)
void takeExam() {
    if (qCount == 0) {
        printf("No questions available!\n");
        return;
    }

    struct Student s;
    printf("Enter Roll Number: ");
    scanf("%d", &s.rollNo);
    getchar();
    printf("Enter Student Name: ");
    fgets(s.name, sizeof(s.name), stdin);
    s.name[strcspn(s.name, "\n")] = 0;

    int studentAnswers[MAX_Q];
    for (int i = 0; i < qCount; i++) studentAnswers[i] = 0; // 0 = unanswered

    struct Stack navStack;      // Stores visited question indices
    struct Stack undoQStack;    // Stores question index of answered questions
    initStack(&navStack);
    initStack(&undoQStack);

    int curr = 0, choice;
    while (1) {
        printf("\n--- Question %d of %d ---\n", curr + 1, qCount);
        printf("%s\n", qBank[curr].text);
        for (int i = 0; i < 4; i++) {
            printf("  %d. %s\n", i + 1, qBank[curr].options[i]);
        }
        printf("Current Saved Answer: %s\n", studentAnswers[curr] == 0 ? "None" : qBank[curr].options[studentAnswers[curr] - 1]);

        printf("\nActions: [1-4] Answer | [5] Next Q | [6] Prev Q (Stack Pop) | [7] Undo Last Answer (Stack Pop) | [8] Submit Exam\n");
        printf("Choose: ");
        scanf("%d", &choice);

        if (choice >= 1 && choice <= 4) {
            studentAnswers[curr] = choice;
            push(&undoQStack, curr);
            printf("Answer %d recorded!\n", choice);
        } else if (choice == 5) {
            if (curr < qCount - 1) {
                push(&navStack, curr);
                curr++;
            } else {
                printf("Already at the last question.\n");
            }
        } else if (choice == 6) {
            int prev = pop(&navStack);
            if (prev != -1) {
                curr = prev;
            } else {
                printf("Navigation Stack is empty (no previous question).\n");
            }
        } else if (choice == 7) {
            int lastAnsweredQ = pop(&undoQStack);
            if (lastAnsweredQ != -1) {
                studentAnswers[lastAnsweredQ] = 0;
                curr = lastAnsweredQ;
                printf("Undid answer for Question %d!\n", lastAnsweredQ + 1);
            } else {
                printf("Undo Stack is empty!\n");
            }
        } else if (choice == 8) {
            break;
        } else {
            printf("Invalid choice.\n");
        }
    }

    // Calculate Score
    int score = 0;
    for (int i = 0; i < qCount; i++) {
        if (studentAnswers[i] == qBank[i].correctOption) {
            score++;
        }
    }
    s.score = score;
    s.rank = 0;
    records[sCount++] = s;

    printf("\nExam Submitted! %s (Roll %d) scored %d / %d\n", s.name, s.rollNo, s.score, qCount);
}

// 3. SORTING: Selection Sort (Descending by Score) for Result Ranking
void sortAndRankResults() {
    if (sCount == 0) {
        printf("No student records found.\n");
        return;
    }

    for (int i = 0; i < sCount - 1; i++) {
        int maxIdx = i;
        for (int j = i + 1; j < sCount; j++) {
            if (records[j].score > records[maxIdx].score) {
                maxIdx = j;
            }
        }
        struct Student temp = records[i];
        records[i] = records[maxIdx];
        records[maxIdx] = temp;
    }

    printf("\n=== EXAMINATION RESULT RANKING ===\n");
    printf("%-6s %-10s %-20s %-10s\n", "Rank", "Roll No", "Name", "Score");
    for (int i = 0; i < sCount; i++) {
        records[i].rank = i + 1;
        printf("%-6d %-10d %-20s %d/%d\n", records[i].rank, records[i].rollNo, records[i].name, records[i].score, qCount);
    }
}

// Helper: Sort by Roll Number Ascending before Binary Search
void sortByRollNo() {
    for (int i = 0; i < sCount - 1; i++) {
        for (int j = 0; j < sCount - i - 1; j++) {
            if (records[j].rollNo > records[j + 1].rollNo) {
                struct Student temp = records[j];
                records[j] = records[j + 1];
                records[j + 1] = temp;
            }
        }
    }
}

// 4. SEARCHING: Binary Search by Roll Number
void searchStudentRecord() {
    if (sCount == 0) {
        printf("No records available to search.\n");
        return;
    }

    // Ensure ranks are updated first, then sort by rollNo for Binary Search
    sortAndRankResults();
    sortByRollNo();

    int targetRoll;
    printf("\nEnter Roll Number to search: ");
    scanf("%d", &targetRoll);

    int low = 0, high = sCount - 1, found = -1;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (records[mid].rollNo == targetRoll) {
            found = mid;
            break;
        } else if (records[mid].rollNo < targetRoll) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }

    if (found != -1) {
        printf("\n--- Record Found ---\n");
        printf("Roll No: %d | Name: %s | Score: %d/%d | Rank: %d\n",
               records[found].rollNo, records[found].name, records[found].score, qCount, records[found].rank);
    } else {
        printf("Student with Roll No %d not found.\n", targetRoll);
    }
}

int main() {
    loadDefaultQuestions();
    int choice;

    while (1) {
        printf("\n=========================================\n");
        printf("  ONLINE EXAMINATION MANAGEMENT SYSTEM\n");
        printf("=========================================\n");
        printf("1. Add Question to Paper (Array)\n");
        printf("2. Take Examination (Array + Stack)\n");
        printf("3. Display Result Ranking (Sorting)\n");
        printf("4. Search Student Record (Binary Search)\n");
        printf("5. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: addQuestion(); break;
            case 2: takeExam(); break;
            case 3: sortAndRankResults(); break;
            case 4: searchStudentRecord(); break;
            case 5: return 0;
            default: printf("Invalid option!\n");
        }
    }
}
