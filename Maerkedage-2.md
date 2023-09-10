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
        ["Databeskyttelsesdagen"] = "28. januar",
        ["Kvindernes internationale kampdag"] = "8. marts",
        ["Arbejdernes internationale kampdag"] = "1. maj",
        ["Danmarks befrielse"] = "5. maj",
        ["Mors dag (anden søndag i maj)"] = "9. maj",
        // Add more anniversaries here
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