# Contributing to Deep World

Deep World is a JavaFX desktop management system — a university project that kept growing into something people actually use. Contributions of any size are welcome, especially small fixes to validation, error dialogs, and the database layer.

## Getting it running

1. Clone the repository and open the folder in **NetBeans** (the project ships with its Ant build), or import it into IntelliJ/Eclipse with JavaFX on the module path.
2. Create a MySQL database named `deep_word`.
3. Point `src/deep_word/DB_deepword.java` at your local MySQL user and password.
4. Run the project — the entry point is `deep_word.Deep_word` (see `nbproject/project.properties`).

Or from the command line, with Ant and JavaFX configured:

```bash
ant clean jar
ant run
```

## Where things live

```text
src/
├── deep_word/   # Entry point, DB connection, shortcuts
├── Login/, Register/, restpasswerd/   # Authentication screens
├── Home/, Admin/, Cousrses/, PDFLib/  # Feature modules (controller + FXML)
├── About/       # About screen
├── Stayil/      # Global CSS theme
└── img/         # Bundled artwork
```

Each feature is a controller paired with an FXML file. Keep SQL out of controllers where you can — `DB_deepword.getConnection()` plus a small DAO or model class is the pattern to aim for.

## Guidelines

- **Never commit credentials.** Local MySQL passwords, `nbproject/private/`, and SQL dumps are git-ignored on purpose.
- **Use try-with-resources** for every `Connection`, `PreparedStatement`, and `ResultSet`.
- **Validate on the controller, enforce in the database.** Both layers should reject bad input.
- **Keep the theme consistent.** Reuse the classes in `src/Stayil/Style_css.css` instead of inline styles.
- **Update the README** if you add a screen or change the setup steps.

## Pull requests

- [ ] The project builds (`ant clean jar`)
- [ ] The screen you touched was tested manually
- [ ] Screenshots included for visual changes
- [ ] Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `refactor:`)

## Code of Conduct

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
