```csharp
namespace StevanFreeborn;

public sealed class GitHubProfile
{
    public Identity Me { get; init; }
    public TechStack Stack { get; init; }
    public EngineeringLog CurrentWork { get; init; }
    public Interests Personal { get; init; }
    public Links Elsewhere { get; init; }

    public GitHubProfile()
    {
        Me = new Identity(
            Name: "Stevan Freeborn",
            Role: "Senior Software Engineer",
            Location: "Olathe, Kansas"
        );

        Personal = new Interests();

        Stack = new TechStack(["C#", "TypeScript", "Go", "Rust"]);

        CurrentWork = new EngineeringLog();
        CurrentWork.AddProject("elm-tui", "Lightweight, Native AOT Elm Architecture framework for .NET TUIs.");
        CurrentWork.AddProject("spectre-console-widgets", "Reusable, immutable TUI widgets for Spectre.Console.");
        CurrentWork.AddProject("my-analytics", "Self-hosted, privacy-first web analytics built in Rust.");
        CurrentWork.AddProject("triage", "Automated Grafana alert triage with Ollama and Discord.");
        CurrentWork.AddProject("FiscalOS", "A simple personal finance app.");
        CurrentWork.AddProject("termato", "Pomodoro timer in your terminal.");
        CurrentWork.AddProject("Zoeae", "My notepad app. It is built in Rust btw.");

        Elsewhere = new Links(
            Site: "https://stevanfreeborn.com",
            Blog: "https://blog.stevanfreeborn.com",
            AtProto: "https://at.stevanfreeborn.com",
            All: "https://links.stevanfreeborn.com"
        );
    }
}

public sealed record Identity(string Name, string Role, string Location);

public sealed record Links(string Site, string Blog, string AtProto, string All);

public sealed class Interests
{
    public string Coffee => "I'll drink any of it, but the stronger the better.";
    public string Tech => "Windows, Terminal, and Neovim...it gets weird.";
    public string Weightlifting => "You can take the bro out of the gym, but not the gym out of the bro.";
}

public sealed class TechStack(IEnumerable<string> languages)
{
    public IEnumerable<string> Primary => languages;
}

public sealed class EngineeringLog
{
    private readonly Dictionary<string, string> _projects = [];
    public IReadOnlyDictionary<string, string> Projects => _projects;
    public void AddProject(string name, string desc) => _projects[name] = desc;
}
```
