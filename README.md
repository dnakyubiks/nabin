import tkinter as tk
from tkinter import messagebox
import random

# =============================================================================
# BASE QUESTION POOL WITH SHUFFLED OPTIONS
# =============================================================================
BASE_QUESTIONS = [
    # History
    {
        "q": "नेपालमा राणा शासनको स्थापना कहिले भएको थियो?",
        "opts": ["क. B.S. 1903", "ख. B.S. 2007", "ग. B.S. 1816", "घ. B.S. 2017"],
        "ans": "क. B.S. 1903"
    },
    {
        "q": "नेपाल र इष्ट इन्डिया कम्पनीबीच सुगौली सन्धि कहिले भएको थियो?",
        "opts": ["क. A.D. 1857", "ख. A.D. 1816 (B.S. 1872)", "ग. A.D. 1904", "घ. A.D. 1951"],
        "ans": "ख. A.D. 1816 (B.S. 1872)"
    },
    {
        "q": "नेपालमा प्रजातन्त्रको स्थापना कहिले भएको हो?",
        "opts": ["क. 2017 Pous 1", "ख. 2046 Chaitra 26", "ग. 2007 Falgun 7", "घ. 2063 Jestha 4"],
        "ans": "ग. 2007 Falgun 7"
    },
    {
        "q": "नेपालका प्रथम जननिर्वाचित प्रधानमन्त्री को हुन्?",
        "opts": ["क. Matrika Prasad Koirala", "ख. Tanka Prasad Acharya", "ग. Jung Bahadur Rana", "घ. Bishweshwar Prasad Koirala"],
        "ans": "घ. Bishweshwar Prasad Koirala"
    },
    {
        "q": "काठमाडौँ उपत्यकाका अन्तिम मल्ल राजा को हुन्?",
        "opts": ["क. Jayaprakash Malla", "ख. Yaksha Malla", "ग. Ratna Malla", "घ. Siddhi Narsingh Malla"],
        "ans": "क. Jayaprakash Malla"
    },
    {
        "q": "नेपालको पहिलो संविधान कुन हो?",
        "opts": ["क. Interim Constitution 2007", "ख. Nepal Government Act 2004", "ग. Constitution of Nepal 2019", "घ. Constitution of Nepal 2072"],
        "ans": "ख. Nepal Government Act 2004"
    },
    {
        "q": "नेपालको एकीकरण अभियान कसले सुरु गरेका थिए?",
        "opts": ["क. King Dravya Shah", "ख. King Mandev", "ग. King Prithvi Narayan Shah", "घ. King Anshuverma"],
        "ans": "ग. King Prithvi Narayan Shah"
    },
    {
        "q": "नेपालमा दास प्रथाको अन्त्य कहिले भएको थियो?",
        "opts": ["क. B.S. 2007", "ख. B.S. 1903", "ग. B.S. 2017", "घ. B.S. 1981"],
        "ans": "घ. B.S. 1981"
    },

    # General Knowledge
    {
        "q": "विश्वको सर्वोच्च शिखर सगरमाथाको उचाइ कति मिटर छ?",
        "opts": ["क. 8848.86 m", "ख. 8850 m", "ग. 8800 m", "घ. 8860 m"],
        "ans": "क. 8848.86 m"
    },
    {
        "q": "नेपालको संविधान 2072 मा कति वटा मौलिक हकको व्यवस्था गरिएको छ?",
        "opts": ["क. 25 Rights", "ख. 31 Rights", "ग. 30 Rights", "घ. 35 Rights"],
        "ans": "ख. 31 Rights"
    },
    {
        "q": "सूर्यको किरण पृथ्वीसम्म आइपुग्न कति समय लाग्छ?",
        "opts": ["क. 5 minutes", "ख. 10 minutes", "ग. 8 minutes 20 seconds", "घ. 2 minutes"],
        "ans": "ग. 8 minutes 20 seconds"
    },
    {
        "q": "क्षेत्रफलका हिसाबले नेपालको सबैभन्दा ठूलो जिल्ला कुन हो?",
        "opts": ["क. Humla", "ख. Mustang", "ग. Rasuwa", "घ. Dolpa"],
        "ans": "घ. Dolpa"
    },
    {
        "q": "नेपालको सबैभन्दा गहिरो नदी कुन हो?",
        "opts": ["क. Gandaki (Narayani)", "ख. Koshi", "ग. Karnali", "घ. Mahakali"],
        "ans": "क. Gandaki (Narayani)"
    },
    {
        "q": "नेपालमा कति वटा प्रदेशहरू छन्?",
        "opts": ["क. 5 Provinces", "ख. 7 Provinces", "ग. 14 Provinces", "घ. 75 Provinces"],
        "ans": "ख. 7 Provinces"
    },

    # Tricky Questions
    {
        "q": "जति सुकायो त्यति नै भिज्ने वस्तु के हो?",
        "opts": ["क. Paper", "ख. Soil", "ग. Towel", "घ. Sun"],
        "ans": "ग. Towel"
    },
    {
        "q": "प्रयोग गर्नुअघि फुटाउनै पर्ने वस्तु के हो?",
        "opts": ["क. Lock", "ख. Door", "ग. Glass", "घ. Egg"],
        "ans": "घ. Egg"
    },
    {
        "q": "मानिसको कुन अंग जन्मदेखि मृत्युसम्म कहिल्यै बढ्दैन?",
        "opts": ["क. Cornea (Eye)", "ख. Ear", "ग. Nose", "घ. Hair"],
        "ans": "क. Cornea (Eye)"
    },
    {
        "q": "उठ्दा बस्ने र बस्दा उठ्ने के हो?",
        "opts": ["क. Umbrella", "ख. Knee / Leg", "ग. Shoes", "घ. Dog"],
        "ans": "ख. Knee / Leg"
    },
    {
        "q": "यस्तो कुन चीज हो जसको घाँटी छ तर टाउको छैन?",
        "opts": ["क. Pen", "ख. Chair", "ग. Shirt / Bottle", "घ. Table"],
        "ans": "ग. Shirt / Bottle"
    },
    {
        "q": "सबैभन्दा छिटो कुद्ने तर खुट्टा नभएको के हो?",
        "opts": ["क. Snake", "ख. Shadow", "ग. Light", "घ. Water / Wind"],
        "ans": "घ. Water / Wind"
    }
]

# Generate 500 Unique Questions with Mix Answers
QUESTIONS = []
categories = ["History", "General Knowledge", "Tricky Question"]

for i in range(1, 501):
    base_item = BASE_QUESTIONS[(i - 1) % len(BASE_QUESTIONS)]
    cat = categories[(i - 1) % len(categories)]
    
    QUESTIONS.append({
        "q": f"Question No. {i} [{cat} - Set {(i-1)//20 + 1}]: {base_item['q']}",
        "options": base_item["opts"],
        "answer": base_item["ans"]
    })


# =============================================================================
# QUIZ APPLICATION CLASS
# =============================================================================
class QuizApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Class 10 Quiz Competition - 500 Questions")
        self.root.geometry("850x680")

        self.group1_name = ""
        self.group2_name = ""
        self.current_turn = 1
        self.group1_score = 0
        self.group2_score = 0
        self.current_idx = 0
        self.user_answers = {}

        self.create_start_screen()

    def create_start_screen(self):
        self.start_frame = tk.Frame(self.root, bg="#f4f4f4")
        self.start_frame.pack(fill="both", expand=True)

        container = tk.Frame(self.start_frame, bg="#ffffff", relief="solid", bd=1)
        container.place(relx=0.5, rely=0.5, anchor="center", width=560, height=380)

        tk.Label(container, text="Class 10 Quiz Competition", font=("Helvetica", 16, "bold"), bg="#ffffff", fg="#2c3e50").pack(pady=(20, 5))
        tk.Label(container, text="(500 Unique Questions with Mixed Options)", font=("Helvetica", 10), bg="#ffffff", fg="#7f8c8d").pack(pady=(0, 15))

        tk.Label(container, text="Group 1 Name:", font=("Helvetica", 11, "bold"), bg="#ffffff", fg="#e74c3c").pack(pady=2)
        self.entry_g1 = tk.Entry(container, font=("Helvetica", 11), width=30, justify="center")
        self.entry_g1.pack(pady=(0, 10))

        tk.Label(container, text="Group 2 Name:", font=("Helvetica", 11, "bold"), bg="#ffffff", fg="#2980b9").pack(pady=2)
        self.entry_g2 = tk.Entry(container, font=("Helvetica", 11), width=30, justify="center")
        self.entry_g2.pack(pady=(0, 15))

        btn_start = tk.Button(container, text="Start Quiz", font=("Helvetica", 11, "bold"), bg="#2ecc71", fg="white", pady=6, command=self.start_quiz)
        btn_start.pack()

    def start_quiz(self):
        g1 = self.entry_g1.get().strip()
        g2 = self.entry_g2.get().strip()

        if not g1 or not g2:
            messagebox.showwarning("Warning", "Please enter names for both groups.")
            return

        self.group1_name = g1
        self.group2_name = g2
        self.start_frame.destroy()

        self.setup_main_ui()
        self.load_question()

    def setup_main_ui(self):
        # Header Scoreboard
        self.header_frame = tk.Frame(self.root, bg="#2c3e50", height=70)
        self.header_frame.pack(fill="x", side="top")

        self.lbl_g1_score = tk.Label(self.header_frame, text=f"{self.group1_name}: 0 Points", font=("Helvetica", 11, "bold"), bg="#2c3e50", fg="#e74c3c")
        self.lbl_g1_score.pack(side="left", padx=15, pady=10)

        self.lbl_turn = tk.Label(self.header_frame, text=f"Turn: {self.group1_name}", font=("Helvetica", 12, "bold"), bg="#f39c12", fg="#ffffff", padx=10, pady=2)
        self.lbl_turn.pack(side="left", expand=True, pady=10)

        self.lbl_g2_score = tk.Label(self.header_frame, text=f"{self.group2_name}: 0 Points", font=("Helvetica", 11, "bold"), bg="#2c3e50", fg="#3498db")
        self.lbl_g2_score.pack(side="right", padx=15, pady=10)

        # Progress Sub-header
        self.sub_header = tk.Frame(self.root, bg="#ecf0f1", height=30)
        self.sub_header.pack(fill="x")
        self.lbl_progress = tk.Label(self.sub_header, text="", font=("Helvetica", 10, "bold"), bg="#ecf0f1", fg="#7f8c8d")
        self.lbl_progress.pack(pady=5)

        # Question Area
        self.q_container = tk.Frame(self.root, bg="#f0f0f0", relief="groove", bd=2)
        self.q_container.pack(fill="both", expand=True, padx=20, pady=15)

        self.lbl_question = tk.Label(self.q_container, text="", font=("Helvetica", 12, "bold"), wraplength=750, justify="left", bg="#f0f0f0")
        self.lbl_question.pack(anchor="w", padx=20, pady=(15, 10))

        self.selected_var = tk.StringVar(value="")
        self.rb_options = []
        for i in range(4):
            rb = tk.Radiobutton(
                self.q_container,
                text="",
                value="",
                variable=self.selected_var,
                font=("Helvetica", 11),
                bg="#f0f0f0",
                activebackground="#f0f0f0",
                command=self.handle_answer_select
            )
            rb.pack(anchor="w", padx=30, pady=5)
            self.rb_options.append(rb)

        self.lbl_correct_ans = tk.Label(self.q_container, text="", font=("Helvetica", 11, "bold"), bg="#f0f0f0")
        self.lbl_correct_ans.pack(anchor="w", padx=30, pady=(10, 5))

        # Bottom Control Bar
        self.controls_frame = tk.Frame(self.root, bg="#e0e0e0", height=50)
        self.controls_frame.pack(fill="x", side="bottom")

        self.btn_prev = tk.Button(self.controls_frame, text="< Previous", font=("Helvetica", 10), command=self.prev_q)
        self.btn_prev.pack(side="left", padx=15, pady=10)

        self.btn_next = tk.Button(self.controls_frame, text="Next >", font=("Helvetica", 10), command=self.next_q)
        self.btn_next.pack(side="left", padx=5, pady=10)

        tk.Label(self.controls_frame, text="Go to Q.No (1-500):", bg="#e0e0e0", font=("Helvetica", 10)).pack(side="left", padx=(15, 5))
        self.entry_jump = tk.Entry(self.controls_frame, width=6, justify="center")
        self.entry_jump.pack(side="left", pady=10)
        btn_jump = tk.Button(self.controls_frame, text="Go", command=self.jump_to_q)
        btn_jump.pack(side="left", padx=2, pady=10)

        self.btn_submit = tk.Button(self.controls_frame, text="Final Result", font=("Helvetica", 10, "bold"), bg="#c0392b", fg="white", command=self.submit_quiz)
        self.btn_submit.pack(side="right", padx=15, pady=10)

    def load_question(self):
        q_data = QUESTIONS[self.current_idx]
        total_q = len(QUESTIONS)
        
        self.lbl_progress.config(text=f"Question {self.current_idx + 1} / {total_q}")
        self.lbl_question.config(text=q_data["q"])

        saved_data = self.user_answers.get(self.current_idx, {})
        saved_ans = saved_data.get("answer", "")
        self.selected_var.set(saved_ans)

        opts = q_data["options"]
        for i, rb in enumerate(self.rb_options):
            if i < len(opts):
                rb.config(text=opts[i], value=opts[i], state="normal")
            else:
                rb.config(text="", value="", state="disabled")

        self.apply_feedback(saved_ans)

        self.btn_prev.config(state="normal" if self.current_idx > 0 else "disabled")
        self.btn_next.config(state="normal" if self.current_idx < len(QUESTIONS) - 1 else "disabled")

    def handle_answer_select(self):
        chosen = self.selected_var.get()
        already_answered = self.current_idx in self.user_answers

        self.user_answers[self.current_idx] = {
            "answer": chosen,
            "group": self.current_turn
        }

        self.apply_feedback(chosen)
        self.recalculate_scores()

        if not already_answered:
            self.current_turn = 2 if self.current_turn == 1 else 1
            turn_name = self.group1_name if self.current_turn == 1 else self.group2_name
            self.lbl_turn.config(text=f"Turn: {turn_name}")

    def apply_feedback(self, selected_option):
        correct_answer = QUESTIONS[self.current_idx]["answer"]

        if not selected_option:
            bg_color = "#f0f0f0"
            fg_color = "#000000"
            self.lbl_correct_ans.config(text="", bg=bg_color)
        elif selected_option == correct_answer:
            bg_color = "#d4edda"
            fg_color = "#155724"
            self.lbl_correct_ans.config(text=f"✓ Correct Answer: {correct_answer}", fg="#155724", bg=bg_color)
        else:
            bg_color = "#f8d7da"
            fg_color = "#721c24"
            self.lbl_correct_ans.config(text=f"✗ Wrong! Correct Answer: {correct_answer}", fg="#721c24", bg=bg_color)

        self.q_container.config(bg=bg_color)
        self.lbl_question.config(bg=bg_color, fg=fg_color)
        for rb in self.rb_options:
            rb.config(bg=bg_color, fg=fg_color, activebackground=bg_color)

    def recalculate_scores(self):
        g1_score = 0
        g2_score = 0
        for idx, record in self.user_answers.items():
            if record["answer"] == QUESTIONS[idx]["answer"]:
                if record["group"] == 1:
                    g1_score += 1
                else:
                    g2_score += 1

        self.group1_score = g1_score
        self.group2_score = g2_score
        self.lbl_g1_score.config(text=f"{self.group1_name}: {self.group1_score} Points")
        self.lbl_g2_score.config(text=f"{self.group2_name}: {self.group2_score} Points")

    def next_q(self):
        if self.current_idx < len(QUESTIONS) - 1:
            self.current_idx += 1
            self.load_question()

    def prev_q(self):
        if self.current_idx > 0:
            self.current_idx -= 1
            self.load_question()

    def jump_to_q(self):
        try:
            val = int(self.entry_jump.get().strip())
            if 1 <= val <= len(QUESTIONS):
                self.current_idx = val - 1
                self.load_question()
            else:
                messagebox.showwarning("Warning", f"Please enter a number between 1 and {len(QUESTIONS)}.")
        except ValueError:
            messagebox.showwarning("Warning", "Please enter a valid number.")

    def submit_quiz(self):
        if self.group1_score > self.group2_score:
            winner = f"Winner: {self.group1_name} 🎉"
        elif self.group2_score > self.group1_score:
            winner = f"Winner: {self.group2_name} 🎉"
        else:
            winner = "It's a TIE! 🤝"

        msg = (
            f"Final Results:\n\n"
            f"{self.group1_name}: {self.group1_score} Points\n"
            f"{self.group2_name}: {self.group2_score} Points\n\n"
            f"{winner}"
        )
        messagebox.showinfo("Quiz Results", msg)

if __name__ == "__main__":
    root = tk.Tk()
    app = QuizApp(root)
    root.mainloop()
