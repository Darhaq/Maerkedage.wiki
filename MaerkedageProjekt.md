```csharp
@using System.Globalization

@page "/"

<h1>Danske Maerkedage</h1>

<div class="calendar">
    <div class="header">
        <button @onclick="ShowPreviousMonth">&lt;</button>
        <h2>@currentMonth.ToString("MMMM yyyy")</h2>
        <button @onclick="ShowNextMonth">&gt;</button>
    </div>

    <table>
        <thead>
            <tr>
                @foreach (var dayOfWeek in Enumerable.Range(0, 7).Select(i => startDate.AddDays(i)))
                {
                    <th>@dayOfWeek.ToString("ddd")</th>
                }
            </tr>
        </thead>
        <tbody>
            @foreach (var week in calendarWeeks)
            {
                <tr>
                    @foreach (var day in week)
                    {
                        <td>
                            <div class="day">
                                <span>@day.Day</span>
                                <ul>
                                    @foreach (var anniversary in GetAnniversariesForDay(day))
                                    {
                                        <li>@anniversary</li>
                                    }
                                </ul>
                            </div>
                        </td>
                    }
                </tr>
            }
        </tbody>
    </table>
</div>

@code {
    private DateTime currentMonth = DateTime.Today;
    private DateTime startDate;
    private List<List<DateTime>> calendarWeeks = new List<List<DateTime>>();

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

    private List<string> GetAnniversariesForDay(DateTime day)
    {
        return danishAnniversaries
            .Where(a => a.Value.ToLowerInvariant().Contains(day.ToString("d. MMMM yyyy", new CultureInfo("da-DK")).ToLowerInvariant()))
            .Select(a => a.Key)
            .ToList();
    }

    private void ShowPreviousMonth()
    {
        currentMonth = currentMonth.AddMonths(-1);
        GenerateCalendar();
    }

    private void ShowNextMonth()
    {
        currentMonth = currentMonth.AddMonths(1);
        GenerateCalendar();
    }

    private void GenerateCalendar()
    {
        startDate = new DateTime(currentMonth.Year, currentMonth.Month, 1);
        var endDate = startDate.AddMonths(1).AddDays(-1);
        calendarWeeks = new List<List<DateTime>>();

        var currentDay = startDate;
        var currentWeek = new List<DateTime>();
        while (currentDay <= endDate)
        {
            currentWeek.Add(currentDay);
            if (currentDay.DayOfWeek == DayOfWeek.Saturday)
            {
                calendarWeeks.Add(currentWeek);
                currentWeek = new List<DateTime>();
            }
            currentDay = currentDay.AddDays(1);
        }

        if (currentWeek.Any())
        {
            calendarWeeks.Add(currentWeek);
        }
    }
}

<style>
    .calendar {
        text-align: center;
        font-size: 16px;
        margin-top: 20px;
    }

    .header {
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    table {
        border-collapse: collapse;
        width: 100%;
    }

    th, td {
        border: 1px solid #ccc;
        padding: 8px;
    }

    th {
        background-color: #f2f2f2;
    }

    .day {
        position: relative;
    }

        .day span {
            font-weight: bold;
        }

    ul {
        list-style: none;
        padding: 0;
        margin: 0;
    }

    li {
        font-size: 14px;
        margin-top: 2px;
    }
</style>
```
