# Weather Diary

import tkinter as tk

from tkinter import ttk, messagebox

from datetime import datetime

import json

import os



class WeatherDiary:

&#x20;   def \_\_init\_\_(self, root):

&#x20;       self.root = root

&#x20;       self.root.title("Weather Diary / Дневник погоды")

&#x20;       self.root.geometry("800x600")

&#x20;       

&#x20;       # Файл для сохранения данных

&#x20;       self.data\_file = "weather\_data.json"

&#x20;       

&#x20;       # Список записей

&#x20;       self.records = \[]

&#x20;       

&#x20;       # Загружаем данные из файла при запуске

&#x20;       self.load\_from\_file()

&#x20;       

&#x20;       # Создаем интерфейс

&#x20;       self.create\_widgets()

&#x20;       

&#x20;       # Отображаем все записи

&#x20;       self.display\_all\_records()

&#x20;   

&#x20;   def create\_widgets(self):

&#x20;       # Рамка для ввода данных

&#x20;       input\_frame = tk.LabelFrame(self.root, text="Добавить запись о погоде", padx=10, pady=10)

&#x20;       input\_frame.pack(padx=10, pady=10, fill="x")

&#x20;       

&#x20;       # Поля ввода

&#x20;       tk.Label(input\_frame, text="Дата (ДД.ММ.ГГГГ):").grid(row=0, column=0, sticky="w", pady=5)

&#x20;       self.date\_entry = tk.Entry(input\_frame, width=20)

&#x20;       self.date\_entry.grid(row=0, column=1, pady=5, padx=5)

&#x20;       self.date\_entry.insert(0, datetime.now().strftime("%d.%m.%Y"))

&#x20;       

&#x20;       tk.Label(input\_frame, text="Температура (°C):").grid(row=0, column=2, sticky="w", pady=5, padx=(20, 0))

&#x20;       self.temp\_entry = tk.Entry(input\_frame, width=10)

&#x20;       self.temp\_entry.grid(row=0, column=3, pady=5, padx=5)

&#x20;       

&#x20;       tk.Label(input\_frame, text="Описание погоды:").grid(row=1, column=0, sticky="w", pady=5)

&#x20;       self.desc\_entry = tk.Entry(input\_frame, width=30)

&#x20;       self.desc\_entry.grid(row=1, column=1, columnspan=2, pady=5, padx=5, sticky="w")

&#x20;       

&#x20;       tk.Label(input\_frame, text="Осадки:").grid(row=1, column=3, sticky="w", pady=5)

&#x20;       self.precip\_var = tk.BooleanVar()

&#x20;       self.precip\_check = tk.Checkbutton(input\_frame, variable=self.precip\_var)

&#x20;       self.precip\_check.grid(row=1, column=4, pady=5)

&#x20;       

&#x20;       # Кнопка добавления записи

&#x20;       add\_button = tk.Button(input\_frame, text="Добавить запись", command=self.add\_record, 

&#x20;                             bg="#4CAF50", fg="white", padx=20)

&#x20;       add\_button.grid(row=2, column=0, columnspan=5, pady=10)

&#x20;       

&#x20;       # Рамка для фильтрации

&#x20;       filter\_frame = tk.LabelFrame(self.root, text="Фильтры", padx=10, pady=10)

&#x20;       filter\_frame.pack(padx=10, pady=5, fill="x")

&#x20;       

&#x20;       tk.Label(filter\_frame, text="Фильтр по дате:").grid(row=0, column=0, sticky="w", pady=5)

&#x20;       self.filter\_date = tk.Entry(filter\_frame, width=20)

&#x20;       self.filter\_date.grid(row=0, column=1, pady=5, padx=5)

&#x20;       

&#x20;       tk.Label(filter\_frame, text="Фильтр по температуре (> °C):").grid(row=0, column=2, sticky="w", pady=5, padx=(20, 0))

&#x20;       self.filter\_temp = tk.Entry(filter\_frame, width=10)

&#x20;       self.filter\_temp.grid(row=0, column=3, pady=5, padx=5)

&#x20;       

&#x20;       # Кнопки фильтрации

&#x20;       filter\_apply = tk.Button(filter\_frame, text="Применить фильтры", command=self.apply\_filters, 

&#x20;                              bg="#2196F3", fg="white")

&#x20;       filter\_apply.grid(row=1, column=0, columnspan=2, pady=10, padx=5)

&#x20;       

&#x20;       filter\_clear = tk.Button(filter\_frame, text="Сбросить фильтры", command=self.display\_all\_records,

&#x20;                              bg="#FF9800", fg="white")

&#x20;       filter\_clear.grid(row=1, column=2, columnspan=2, pady=10, padx=5)

&#x20;       

&#x20;       # Таблица для отображения записей

&#x20;       tree\_frame = tk.Frame(self.root)

&#x20;       tree\_frame.pack(padx=10, pady=10, fill="both", expand=True)

&#x20;       

&#x20;       # Создаем Treeview с прокруткой

&#x20;       columns = ("Дата", "Температура", "Описание", "Осадки")

&#x20;       self.tree = ttk.Treeview(tree\_frame, columns=columns, show="headings", height=15)

&#x20;       

&#x20;       # Определяем заголовки

&#x20;       for col in columns:

&#x20;           self.tree.heading(col, text=col)

&#x20;           self.tree.column(col, width=150)

&#x20;       

&#x20;       self.tree.column("Дата", width=120)

&#x20;       self.tree.column("Температура", width=100)

&#x20;       self.tree.column("Описание", width=300)

&#x20;       self.tree.column("Осадки", width=80)

&#x20;       

&#x20;       # Добавляем скроллбар

&#x20;       scrollbar = ttk.Scrollbar(tree\_frame, orient="vertical", command=self.tree.yview)

&#x20;       self.tree.configure(yscrollcommand=scrollbar.set)

&#x20;       

&#x20;       self.tree.pack(side="left", fill="both", expand=True)

&#x20;       scrollbar.pack(side="right", fill="y")

&#x20;       

&#x20;       # Привязываем двойной клик для удаления записи

&#x20;       self.tree.bind("<Double-1>", self.delete\_record)

&#x20;       

&#x20;       # Кнопки управления

&#x20;       control\_frame = tk.Frame(self.root)

&#x20;       control\_frame.pack(padx=10, pady=5)

&#x20;       

&#x20;       save\_button = tk.Button(control\_frame, text="Сохранить в файл", command=self.save\_to\_file,

&#x20;                              bg="#9C27B0", fg="white", padx=15)

&#x20;       save\_button.pack(side="left", padx=5)

&#x20;       

&#x20;       delete\_all\_button = tk.Button(control\_frame, text="Удалить все записи", command=self.delete\_all\_records,

&#x20;                                    bg="#f44336", fg="white", padx=15)

&#x20;       delete\_all\_button.pack(side="left", padx=5)

&#x20;       

&#x20;       # Статусная строка

&#x20;       self.status\_label = tk.Label(self.root, text="Готов к работе", bd=1, relief=tk.SUNKEN, anchor=tk.W)

&#x20;       self.status\_label.pack(side="bottom", fill="x")

&#x20;   

&#x20;   def validate\_input(self, date\_str, temp\_str, desc\_str):

&#x20;       """Проверка корректности ввода"""

&#x20;       errors = \[]

&#x20;       

&#x20;       # Проверка даты

&#x20;       try:

&#x20;           datetime.strptime(date\_str, "%d.%m.%Y")

&#x20;       except ValueError:

&#x20;           errors.append("Неверный формат даты. Используйте ДД.ММ.ГГГГ")

&#x20;       

&#x20;       # Проверка температуры

&#x20;       try:

&#x20;           float(temp\_str)

&#x20;       except ValueError:

&#x20;           errors.append("Температура должна быть числом")

&#x20;       

&#x20;       # Проверка описания

&#x20;       if not desc\_str.strip():

&#x20;           errors.append("Описание погоды не может быть пустым")

&#x20;       

&#x20;       if errors:

&#x20;           messagebox.showerror("Ошибка ввода", "\\n".join(errors))

&#x20;           return False

&#x20;       return True

&#x20;   

&#x20;   def add\_record(self):

&#x20;       """Добавление новой записи"""

&#x20;       date\_str = self.date\_entry.get()

&#x20;       temp\_str = self.temp\_entry.get()

&#x20;       desc\_str = self.desc\_entry.get()

&#x20;       precip = "Да" if self.precip\_var.get() else "Нет"

&#x20;       

&#x20;       if self.validate\_input(date\_str, temp\_str, desc\_str):

&#x20;           record = {

&#x20;               "date": date\_str,

&#x20;               "temperature": float(temp\_str),

&#x20;               "description": desc\_str,

&#x20;               "precipitation": precip,

&#x20;               "timestamp": datetime.now().isoformat()

&#x20;           }

&#x20;           

&#x20;           self.records.append(record)

&#x20;           self.display\_all\_records()

&#x20;           

&#x20;           # Очищаем поля (кроме даты)

&#x20;           self.temp\_entry.delete(0, tk.END)

&#x20;           self.desc\_entry.delete(0, tk.END)

&#x20;           self.precip\_var.set(False)

&#x20;           

&#x20;           # Автоматически сохраняем в файл

&#x20;           self.save\_to\_file()

&#x20;           

&#x20;           self.status\_label.config(text=f"Запись добавлена. Всего записей: {len(self.records)}")

&#x20;   

&#x20;   def display\_all\_records(self):

&#x20;       """Отображение всех записей"""

&#x20;       self.display\_records(self.records)

&#x20;       self.status\_label.config(text=f"Показаны все записи. Всего: {len(self.records)}")

&#x20;   

&#x20;   def display\_records(self, records):

&#x20;       """Отображение записей в таблице"""

&#x20;       # Очищаем таблицу

&#x20;       for item in self.tree.get\_children():

&#x20;           self.tree.delete(item)

&#x20;       

&#x20;       # Добавляем записи в таблицу

&#x20;       for record in records:

&#x20;           self.tree.insert("", "end", values=(

&#x20;               record\["date"],

&#x20;               f"{record\['temperature']:.1f}°C",

&#x20;               record\["description"],

&#x20;               record\["precipitation"]

&#x20;           ))

&#x20;   

&#x20;   def apply\_filters(self):

&#x20;       """Применение фильтров"""

&#x20;       filtered\_records = self.records.copy()

&#x20;       

&#x20;       # Фильтр по дате

&#x20;       filter\_date = self.filter\_date.get().strip()

&#x20;       if filter\_date:

&#x20;           filtered\_records = \[r for r in filtered\_records if r\["date"] == filter\_date]

&#x20;       

&#x20;       # Фильтр по температуре

&#x20;       filter\_temp = self.filter\_temp.get().strip()

&#x20;       if filter\_temp:

&#x20;           try:

&#x20;               temp\_threshold = float(filter\_temp)

&#x20;               filtered\_records = \[r for r in filtered\_records if r\["temperature"] > temp\_threshold]

&#x20;           except ValueError:

&#x20;               messagebox.showerror("Ошибка", "Введите число для фильтра по температуре")

&#x20;               return

&#x20;       

&#x20;       self.display\_records(filtered\_records)

&#x20;       

&#x20;       filter\_info = \[]

&#x20;       if filter\_date:

&#x20;           filter\_info.append(f"дата={filter\_date}")

&#x20;       if filter\_temp:

&#x20;           filter\_info.append(f"температура > {filter\_temp}°C")

&#x20;       

&#x20;       filter\_text = ", ".join(filter\_info) if filter\_info else "без фильтров"

&#x20;       self.status\_label.config(text=f"Показано записей: {len(filtered\_records)} (фильтры: {filter\_text})")

&#x20;   

&#x20;   def delete\_record(self, event):

&#x20;       """Удаление выбранной записи по двойному клику"""

&#x20;       selected\_item = self.tree.selection()

&#x20;       if selected\_item:

&#x20;           if messagebox.askyesno("Подтверждение", "Удалить выбранную запись?"):

&#x20;               item\_values = self.tree.item(selected\_item\[0])\['values']

&#x20;               

&#x20;               # Находим и удаляем запись из списка

&#x20;               self.records = \[r for r in self.records if not (

&#x20;                   r\["date"] == item\_values\[0] and 

&#x20;                   f"{r\['temperature']:.1f}°C" == item\_values\[1] and

&#x20;                   r\["description"] == item\_values\[2] and

&#x20;                   r\["precipitation"] == item\_values\[3]

&#x20;               )]

&#x20;               

&#x20;               self.display\_all\_records()

&#x20;               self.save\_to\_file()

&#x20;               

&#x20;               self.status\_label.config(text="Запись удалена")

&#x20;   

&#x20;   def delete\_all\_records(self):

&#x20;       """Удаление всех записей"""

&#x20;       if messagebox.askyesno("Подтверждение", "Вы уверены, что хотите удалить ВСЕ записи?"):

&#x20;           self.records = \[]

&#x20;           self.display\_all\_records()

&#x20;           self.save\_to\_file()

&#x20;           self.status\_label.config(text="Все записи удалены")

&#x20;   

&#x20;   def save\_to\_file(self):

&#x20;       """Сохранение записей в JSON файл"""

&#x20;       try:

&#x20;           with open(self.data\_file, 'w', encoding='utf-8') as f:

&#x20;               json.dump(self.records, f, ensure\_ascii=False, indent=4)

&#x20;           self.status\_label.config(text=f"Данные сохранены в {self.data\_file}")

&#x20;       except Exception as e:

&#x20;           messagebox.showerror("Ошибка сохранения", f"Не удалось сохранить файл: {str(e)}")

&#x20;   

&#x20;   def load\_from\_file(self):

&#x20;       """Загрузка записей из JSON файла"""

&#x20;       if os.path.exists(self.data\_file):

&#x20;           try:

&#x20;               with open(self.data\_file, 'r', encoding='utf-8') as f:

&#x20;                   self.records = json.load(f)

&#x20;               self.status\_label.config(text=f"Загружено записей из файла: {len(self.records)}")

&#x20;           except Exception as e:

&#x20;               messagebox.showwarning("Ошибка загрузки", f"Не удалось загрузить файл: {str(e)}")

&#x20;               self.records = \[]



if \_\_name\_\_ == "\_\_main\_\_":

&#x20;   root = tk.Tk()

&#x20;   app = WeatherDiary(root)

&#x20;   root.mainloop()

