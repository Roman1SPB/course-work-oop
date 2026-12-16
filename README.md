# course-work-oop

Задача 0:\
Я пока что не разбираюсь в технологии Qt, поэтому структура проекта изменится при переходе от второго шага к третьему\
Здесь же я опишу структуру телефонного справчоника для консольного приложения\

Класс телефнного справочника(class PhoneBook):\
    `vector<Contact>` массив контактов\
    void list_all() выводим все контакты на консоль\
    void add_contact()\
    void remove_contact(id)\
    void sort(field?)\

Класс телефонного контаката(class Contact):\
    int id(возможно тип id будет другим)\
    string firstName\
    string lastName\
    string middleName\
    string address(можно сделать класс, который будет сожержать несколько строк типа страна, город, район и т. д)\
    string birthDate(можно сделать класс, который будет содержать 1 байт под месяц, 1 байт под день и 2 байта под год)\
    string email\
    `vector<Number>`, где Number это объект класса, описанный ниже\
    bool check_input(), которая проверит корректность данных на вводе(она наверняка будет вызывать check_names(), check_email() и др.)\

Класс номер телефона(class Number):\
    string number\
    category enum {WORK=0, HOME=1, SERVICE=2}\

В целом, пока всё, в ходе работы буду менять этот файл\