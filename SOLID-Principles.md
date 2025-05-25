# 🧱 SOLID принципи в обектно-ориентираното програмиране

Принципите от SOLID помагат за създаване на добре структурирани, устойчиви и лесни за поддръжка софтуерни системи. Те са пет на брой:

---

## ✅ S — Single Responsibility Principle (Принцип на единствената отговорност)

**Класът трябва да има само една отговорност.**

🔸 Всеки клас трябва да се фокусира само върху една функционалност от системата.

```csharp
// ❌ Лош пример:
public class ReportManager
{
    public void GenerateReport() { }
    public void SaveToFile() { }
    public void EmailReport() { } // 3 отговорности!
}

// ✅ Добър пример:
public class ReportGenerator
{
    public void Generate() { }
}

public class ReportSaver
{
    public void SaveToFile() { }
}

public class ReportEmailer
{
    public void Email() { }
}
