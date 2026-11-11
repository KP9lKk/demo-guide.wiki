# Справка по Avalonia для начинающих: StackPanel, TextBlock, TextBox, Button

## 1. StackPanel — контейнер для расположения элементов

**StackPanel** размещает дочерние элементы друг за другом: по вертикали (по умолчанию) или по горизонтали.

### Основные свойства

| Свойство | Описание |
|---|---|
| `Orientation` | Направление укладки: `Vertical` (по умолчанию) или `Horizontal`. |
| `Spacing` | Отступ между дочерними элементами. |
| `Margin` | Внешние отступы панели. |

### Пример 1: Вертикальная укладка

```xml
<StackPanel Spacing="10">
    <TextBlock Text="Item 1" />
    <TextBlock Text="Item 2" />
    <TextBlock Text="Item 3" />
    <Button Content="Click Me" />
</StackPanel>
```

### Пример 2: Горизонтальная укладка

```xml
<StackPanel Orientation="Horizontal" Spacing="5">
    <Button Content="Назад" />
    <Button Content="Вперёд" />
    <Button Content="Обновить" />
</StackPanel>
```

### Пример 3: Вложенные StackPanel

```xml
<StackPanel Spacing="10">
    <TextBlock Text="Главное меню" FontSize="20" FontWeight="Bold" />
    <StackPanel Orientation="Horizontal" Spacing="5">
        <Button Content="Файл" />
        <Button Content="Правка" />
        <Button Content="Вид" />
    </StackPanel>
</StackPanel>
```

---

## 2. TextBlock — отображение текста

**TextBlock** показывает текст, который пользователь не может редактировать. Отлично подходит для заголовков, подписей и сообщений.

### Основные свойства

| Свойство | Описание |
|---|---|
| `Text` | Отображаемый текст. |
| `FontSize` | Размер шрифта. |
| `FontWeight` | Насыщенность (`Bold`, `Normal`). |
| `Foreground` | Цвет текста. |
| `TextWrapping` | Перенос текста (`Wrap`, `NoWrap`). |

### Пример: Заголовок и подпись

```xml
<StackPanel Spacing="5">
    <TextBlock Text="Добро пожаловать!" FontSize="24" FontWeight="Bold" />
    <TextBlock Text="Введите данные ниже" Foreground="Gray" />
</StackPanel>
```

### Обращение к TextBlock из code-behind

Чтобы менять текст во время работы программы, задайте элементу имя через `x:Name` или просто `Name`:

```xml
<TextBlock x:Name="StatusText" Text="Готово" Foreground="Green" />
```

```csharp
// Прочитать текущее значение
string current = StatusText.Text;

// Изменить текст и цвет
StatusText.Text = "Загрузка...";
StatusText.Foreground = Avalonia.Media.Brushes.Red;
```

---

## 3. TextBox — ввод текста

**TextBox** позволяет пользователю вводить и редактировать текст.

### Основные свойства

| Свойство | Описание |
|---|---|
| `Text` | Текст в поле ввода. |
| `PlaceholderText` | Подсказка, отображаемая, когда поле пустое. |
| `PasswordChar` | Символ-заменитель для ввода пароля. |
| `IsReadOnly` | Только для чтения. |
| `AcceptsReturn` | Многострочный режим. |

### Пример 1: Однострочное поле с подсказкой

```xml
<StackPanel Spacing="5">
    <TextBlock Text="Имя:" />
    <TextBox x:Name="NameTextBox" PlaceholderText="Введите ваше имя" />
</StackPanel>
```

### Пример 2: Поле для пароля

```xml
<StackPanel Spacing="5">
    <TextBlock Text="Пароль:" />
    <TextBox x:Name="PasswordTextBox" PasswordChar="•" />
</StackPanel>
```

### Пример 3: Многострочное поле

```xml
<TextBox x:Name="NotesTextBox"
         PlaceholderText="Заметки..."
         AcceptsReturn="True"
         TextWrapping="Wrap"
         Height="120" />
```

### Чтение введённого текста из code-behind

```csharp
string name = NameTextBox.Text ?? "";

// Очистить поле
NameTextBox.Text = string.Empty;

// Установить текст программно
NameTextBox.Text = "Значение по умолчанию";
```

---

## 4. Button — кнопка

**Button** реагирует на нажатия. Обработчик клика задаётся в XAML через атрибут `Click`.

### Основные свойства

| Свойство | Описание |
|---|---|
| `Content` | Текст или другой элемент внутри кнопки. |
| `IsDefault` | Срабатывает по клавише `Enter`. |
| `IsCancel` | Срабатывает по клавише `Escape`. |
| `IsEnabled` | Доступна ли кнопка для нажатия. |

### Пример: Кнопка с обработчиком

```xml
<Button x:Name="SubmitButton"
        Content="Отправить"
        Click="OnSubmitClick" />
```

### Обработчик в code-behind

```csharp
using Avalonia.Controls;
using Avalonia.Interactivity;

private void OnSubmitClick(object sender, RoutedEventArgs e)
{
    // sender — это та самая кнопка, которая была нажата
    var button = (Button)sender;

    // Что-то делаем с уже существующими элементами
    StatusText.Text = "Кнопка нажата!";
}
```

---

## 5. Комплексный пример: форма регистрации

Разметка формы целиком в XAML, а в code-behind — только работа с уже созданными элементами.

### XAML (MainWindow.axaml)

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        x:Class="MyApp.MainWindow"
        Title="Регистрация"
        Width="400" Height="350">

    <StackPanel Spacing="10" Margin="20">

        <!-- Заголовок -->
        <TextBlock Text="Регистрация"
                   FontSize="22"
                   FontWeight="Bold" />

        <!-- Поле имени -->
        <TextBlock Text="Имя:" />
        <TextBox x:Name="NameTextBox"
                 PlaceholderText="Введите ваше имя" />

        <!-- Поле пароля -->
        <TextBlock Text="Пароль:" />
        <TextBox x:Name="PasswordTextBox"
                 PasswordChar="•" />

        <!-- Кнопки -->
        <StackPanel Orientation="Horizontal" Spacing="10">
            <Button x:Name="SubmitButton"
                    Content="Зарегистрироваться"
                    Click="OnSubmitClick" />
            <Button x:Name="ClearButton"
                    Content="Очистить"
                    Click="OnClearClick" />
        </StackPanel>

        <!-- Сообщение о результате -->
        <TextBlock x:Name="MessageText"
                   Foreground="Gray"
                   TextWrapping="Wrap" />

    </StackPanel>
</Window>
```

### Code-behind (MainWindow.axaml.cs)

```csharp
using Avalonia.Controls;
using Avalonia.Interactivity;
using Avalonia.Media;

namespace MyApp
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        // Нажатие на кнопку "Зарегистрироваться"
        private void OnSubmitClick(object sender, RoutedEventArgs e)
        {
            // Читаем данные из уже существующих TextBox
            string name = NameTextBox.Text ?? "";
            string password = PasswordTextBox.Text ?? "";

            // Проверяем заполнение
            if (string.IsNullOrWhiteSpace(name) || string.IsNullOrWhiteSpace(password))
            {
                MessageText.Text = "Заполните все поля!";
                MessageText.Foreground = Brushes.Red;
                return;
            }

            // Показываем результат
            MessageText.Text = $"Добро пожаловать, {name}!";
            MessageText.Foreground = Brushes.Green;
        }

        // Нажатие на кнопку "Очистить"
        private void OnClearClick(object sender, RoutedEventArgs e)
        {
            // Очищаем уже существующие элементы — новых не создаём
            NameTextBox.Text = string.Empty;
            PasswordTextBox.Text = string.Empty;
            MessageText.Text = string.Empty;
        }
    }
}
```

**Как это работает:**
- В XAML описана вся структура окна: контейнеры, подписи, поля, кнопки.
- Атрибут `x:Name` даёт элементу имя, по которому к нему можно обратиться из C#.
- Атрибут `Click="OnSubmitClick"` связывает событие нажатия кнопки с методом в code-behind.
- В code-behind мы только **читаем** и **изменяем свойства** уже существующих элементов. Ничего нового не создаём.

---

## 6. Сводная таблица: что делать из кода

| Действие | Пример кода |
|---|---|
| Прочитать текст из TextBox | `string s = NameTextBox.Text;` |
| Изменить текст TextBox | `NameTextBox.Text = "Новое";` |
| Очистить TextBox | `NameTextBox.Text = string.Empty;` |
| Изменить текст TextBlock | `StatusText.Text = "Готово";` |
| Изменить цвет TextBlock | `StatusText.Foreground = Brushes.Red;` |
| Включить/выключить кнопку | `SubmitButton.IsEnabled = false;` |
| Изменить надпись на кнопке | `SubmitButton.Content = "Ждите...";` |
| Получить нажатую кнопку | `var b = (Button)sender;` |

---

## 7. Полезные советы

1. **Один корневой элемент на окно.** Окно может содержать только один дочерний элемент. Если элементов несколько — оберните их в `StackPanel` (или другой контейнер).

2. **Имя через `x:Name`.** Обратиться к элементу из code-behind можно только если у него есть `x:Name`.

3. **`Spacing` удобнее `Margin`.** Для одинаковых отступов между элементами `StackPanel` используйте `Spacing`, а не задавайте `Margin` каждому элементу.

4. **Событие `Click`, а не `PointerPressed`.** Для кнопок всегда используйте `Click` — оно учитывает клавиатуру и особенности ввода.

5. **Не создавайте элементы в C#.** Всё, что можно описать в XAML, описывайте в XAML. В code-behind — только логика работы с уже готовыми элементами. Так код проще читать и поддерживать.

---

## Дополнительные ресурсы

- Официальная документация: [docs.avaloniaui.net](https://docs.avaloniaui.net)
- Руководство для начинающих: [Avalonia Docs — Getting Started](https://docs.avaloniaui.net/docs/get-started)
- Примеры на GitHub: [AvaloniaUI/Avalonia](https://github.com/AvaloniaUI/Avalonia)