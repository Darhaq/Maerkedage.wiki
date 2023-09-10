/// Index.razor

```csharp
@page "/"

<link rel="stylesheet" href="AnniversaryCalendar.razor.css" />

<h1>Maerkedage</h1>

<div class="calendar">
    @foreach (var year in Enumerable.Range(DateTime.Now.Year, 1))
    {
    <div class="year">
        <h2>@year</h2>
        <ul>
            @foreach (var anniversary in danishAnniversaries)
            {
                <li>@anniversary.Key: @anniversary.Value</li>
            }
        </ul>
    </div>
    }
</div>

@code {
    private Dictionary<string, string> danishAnniversaries = new Dictionary<string, string>
    {
        ["Databeskyttelsesdagen"] = "28. januar 2023",
        ["Kvindernes internationale kampdag"] = "8. marts 2023",
        ["Arbejdernes internationale kampdag"] = "1. maj 2023",
        ["Danmarks befrielse"] = "5. maj 2023",
        ["Mors dag (anden søndag i maj)"] = "14. maj 2023",
        ["Fars dag"] = "5. juni 2023",
        ["Nytårsdag"] = "1. januar 2023",
        ["Skærtorsdag"] = "6. april 2023",
        ["Langfredag"] = "7. april 2023",
        ["Påskedag"] = "9. april 2023",
        ["2. påskedag"] = "10. april 2023",
        ["Store bededag"] = "5. maj 2023",
        ["Kristi himmelfartsdag"] = "18. maj 2023",
        ["Nytårsdag"] = "1. januar 2023",
        ["Pinsedag"] = "28. maj 2023",
        ["2. pinsedag"] = "29. maj 2023",
        ["Grundlovsdag"] = "5. juni 2023",
        ["Juleaften"] = "24. december 2023",
        ["Juledag"] = "25. december 2023",
        ["2. juledag"] = "26. december 2023",
        ["Nytårsaften"] = "31. december 2023",
        ["Helligtrekongersdag"] = "6. januar 2023",
        ["Valentinsdag"] = "14. februar 2023",
        ["Fastelavn"] = "19. februar 2023",
        ["Dyredag"] = "4. oktober 2023",
        ["Allehelgensaften"] = "31. oktober 2023",
        ["Mortensdag"] = "11. november 2023",
        ["Black Friday"] = "24. november 2023",
    };
}

<style>
    .calendar {
        text-align: center;
        font-size: 18px;
        margin-top: 20px;
    }

    .year {
        border: 2px solid #333;
        margin: 20px;
        padding: 10px;
        background-color: #f2f2f2;
    }

    ul {
        list-style: none;
        padding: 0;
    }

    li {
        font-size: 16px;
        margin-top: 5px;
    }
</style>
```

/// Index.razor.css
```csharp
.calendar {
    text-align: center;
    font-size: 18px;
    margin-top: 20px;
}

.year {
    border: 2px solid #333;
    margin: 20px;
    padding: 10px;
    background-color: #f2f2f2;
}

ul {
    list-style: none;
    padding: 0;
}

li {
    font-size: 16px;
    margin-top: 5px;
}
```