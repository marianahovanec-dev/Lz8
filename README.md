# Завдання 1
## Алгоритм програми
рограма створює динамічний одновимірний масив цілих чисел за допомогою оператора new, заповнює його випадковими значеннями та виводить їх у dataGridView1. Під час обробки для кожного елемента підраховується кількість його входжень у масив; числа з частотою 1 виводяться у listBox1 та діалогове вікно MessageBox, після чого виділена пам'ять звільняється оператором delete[].

## Код
```
private: System::Void MyForm_Load(System::Object^ sender, System::EventArgs^ e) {
    dataGridView1->ColumnCount = 1;
    dataGridView1->Columns[0]->Name = "Value";
}
private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
    int size = 12;                     // розмір динамічного масиву
    int* arr = new int[size];          // виділення динамічної пам'яті під масив

    dataGridView1->Rows->Clear();
    listBox1->Items->Clear();

    // Заповнення масиву випадковими числами (наприклад, від -5 до 10, щоб були повтори й унікальні)
    for (int i = 0; i < size; i++) {
        arr[i] = rand() % 16 - 5;
        dataGridView1->Rows->Add(arr[i]);
    }

    // Пошук чисел, які входять у масив лише один раз
    String^ resultText = "";
    int uniqueCount = 0;

    for (int i = 0; i < size; i++) {
        int freq = 0;
        for (int j = 0; j < size; j++) {
            if (arr[i] == arr[j]) {
                freq++;
            }
        }
        if (freq == 1) {
            listBox1->Items->Add(arr[i].ToString());
            if (uniqueCount > 0) resultText += ", ";
            resultText += arr[i].ToString();
            uniqueCount++;
        }
    }

    if (uniqueCount == 0) {
        listBox1->Items->Add("Немає");
        MessageBox::Show("У масиві немає чисел, які входять лише один раз.");
    }
    else {
        MessageBox::Show("Числа, що входять лише один раз: " + resultText);
    }

    // Звільнення динамічної пам'яті
    delete[] arr;
}
```
<img width="1055" height="559" alt="image" src="https://github.com/user-attachments/assets/7d8630e6-c938-4320-93f5-15c2ef988f38" />
# Завдання 2
## Алгоритм програми
На вкладці tabPage2 двічі клікни по кнопці «Виконати» (button2) — Visual Studio створить обробник button2_Click і підв'яже його до події Click.

Встав усередину button2_Click код із пункту 3 (якщо створився порожній метод button2_Click, просто встав код у нього).

Збережи файл (Ctrl + S), запусти програму (F5 / Ctrl + F5), перейди на tabPage2 і натисни «Обчислити суму».
## Код
```
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
    int rows = 4;                      // кількість рядків матриці
    int cols = 5;                      // кількість стовпців матриці

    // Виділення пам'яті під динамічний двовимірний масив
    int** arr = new int*[rows];
    for (int i = 0; i < rows; i++) {
        arr[i] = new int[cols];
    }

    // Налаштування розміру таблиці dataGridView2 та очищення списку
    dataGridView2->RowCount = rows;
    dataGridView2->ColumnCount = cols;
    listBox2->Items->Clear();

    // Заповнення матриці випадковими числами та виведення у dataGridView2
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            arr[i][j] = rand() % 21 - 10; // випадкові числа від -10 до 10
            dataGridView2->Rows[i]->Cells[j]->Value = arr[i][j].ToString();
        }
    }

    // Обчислення суми кожного рядка матриці
    String^ summaryText = "";
    for (int i = 0; i < rows; i++) {
        int rowSum = 0;
        for (int j = 0; j < cols; j++) {
            rowSum += arr[i][j];
        }

        String^ line = "Рядок " + (i + 1).ToString() + ": сума = " + rowSum.ToString();
        listBox2->Items->Add(line);

        if (i > 0) summaryText += "\n";
        summaryText += line;
    }

    MessageBox::Show(summaryText, "Суми рядків матриці");

    // Звільнення динамічної пам'яті (спочатку кожен рядок, потім масив вказівників)
    for (int i = 0; i < rows; i++) {
        delete[] arr[i];
    }
    delete[] arr;
}
```
<img width="873" height="541" alt="image" src="https://github.com/user-attachments/assets/139dab3d-7778-43ff-8f98-08902fac82f7" />
# Висновок
Під час виконання лабораторної роботи № 8 у середовищі C++/CLI Windows Forms опановано практичні навички роботи з вказівниками, динамічною пам'яттю (new / delete[]) та елементами інтерфейсу DataGridView і ListBox. У першому завданні  реалізовано створення одновимірного динамічного масиву, заповнення його випадковими числами, пошук чисел, що зустрічаються лише один раз, виведення результатів і звільнення пам'яті. У другому завданні реалізовано роботу з динамічним двовимірним масивом (int**), обчислення сум кожного рядка матриці з виведенням результатів та послідовне звільнення виділеної пам'яті.
