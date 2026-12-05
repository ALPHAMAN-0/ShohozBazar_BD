# C4 Deployment: where the parts run

This supplementary diagram shows where the parts run. The repository has no hosting, container or
build file. The app runs on a user's own computer from the project folder, as the README describes.
It is for developers and operators.

```mermaid
flowchart TB
    subgraph pc ["User computer [Deployment node: Windows, macOS or Linux]"]
        subgraph py ["Python runtime [Deployment node: Python 3.10+ with Tk 8.6+]"]
            numpy["<b>NumPy</b><br/>[Deployment node: installed with pip]"]
            app["<b>Desktop App</b><br/>[Container: Python and Tkinter]<br/>Started with python main.py"]
            gen["<b>Sample Data Generator</b><br/>[Container: Python script]<br/>Run by hand when needed"]
        end
        folder[("<b>Data Folder</b><br/>[Container: JSON and CSV files]<br/>Next to main.py")]
        reports[("<b>Reports Folder</b><br/>[Container: text files]<br/>Created on the first saved report")]
        log[("<b>Error Log</b><br/>[Container: text file]<br/>Created on the first unexpected error")]
    end

    app -->|"Uses for statistics<br/>[Python import]"| numpy
    app -->|"Reads and writes<br/>[JSON and CSV, UTF-8]"| folder
    app -->|"Writes the weekly report<br/>[UTF-8 file]"| reports
    app -->|"Writes unexpected errors<br/>[logging]"| log
    gen -->|"Writes illustrative data<br/>[JSON and CSV, UTF-8]"| folder

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class app,gen,folder,reports,log c4container
    style pc fill:none,stroke:#444444
    style py fill:none,stroke:#444444
```

Production hosting is not applicable: the app is not hosted. The diagram shows the only run mode
the repository describes.

**Evidence:** `README.md` ("Quick start", "Requirements"), `requirements.txt`, `pyproject.toml`, `config.py` (paths), `.gitignore`
