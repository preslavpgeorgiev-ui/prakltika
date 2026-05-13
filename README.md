# prakltika

# 1. Създай проект
dotnet new razor -n RecipeApp

# 2. Добави Entity Framework
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools

# 3. Създай миграция
dotnet ef migrations add InitialCreate

# 4. Приложи миграцията
dotnet ef database update

# 5. Стартирай приложението
dotnet run

RecipeApp/
├── Pages/
│   ├── Index.cshtml              # Начална страница
│   ├── Recipes/
│   │   ├── Index.cshtml          # Всички рецепти
│   │   ├── Create.cshtml         # Добави рецепта
│   │   ├── Details.cshtml        # Детайли
│   │   ├── Edit.cshtml           # Редактирай
│   │   └── Delete.cshtml         # Изтрий
│   └── Categories/
│       ├── Index.cshtml
│       ├── Create.cshtml
│       ├── Edit.cshtml
│       └── Delete.cshtml
├── Models/
│   ├── Recipe.cs
│   └── Category.cs
├── Data/
│   └── ApplicationDbContext.cs
└── wwwroot/
    ├── css/site.css
    └── uploads/                   # Снимки на рецепти
