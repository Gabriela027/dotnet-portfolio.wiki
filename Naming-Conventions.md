# 🏷️ Конвенции за именуване в C#

Добри практики при именуване в C# код, съобразени с [Microsoft C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

---

## ✅ Общи принципи
- Използвай **ясни, описателни и кратки имена**
- Избягвай съкращения като `str`, `val`, `tmp`, `obj`
- Поддържай последователност в целия проект
- Използвай **английски език** за имената (освен в учебни примери)

---

## 📦 PascalCase (с главна буква на всяка дума)
Използва се за:
- Класове: `StudentManager`
- Интерфейси: `IRepository`, `ILogger`
- Методи: `CalculateTotal()`
- Properties: `FirstName`, `IsEnabled`

```csharp
public class UserProfile
{
    public string FirstName { get; set; }
    public string LastName { get; set; }

    public void UpdateProfile() { }
}
