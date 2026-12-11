# Folder Naming Enforcement

A repository that enforces consistent folder and file naming conventions for changesets using GitHub Actions.

## Purpose

This repository demonstrates automated validation of naming conventions for database changesets. It ensures that all submissions follow a standardized naming pattern, making it easy to organize, track, and manage changes across the system.

## Naming Convention

### Folder Structure

Folders in the `db/` directory must follow this pattern:

```
SUB-####-description
```

Where:
- `SUB-` is a required prefix
- `####` is a numeric identifier (one or more digits)
- `-` is a required separator
- `description` is an alphanumeric description (can include underscores and hyphens)

**Example:** `SUB-123-initial-setup`, `SUB-456_config`, `SUB-789-user-management`

### File Structure

Files within a changeset folder must:
- Be XML files (`.xml` extension)
- Begin with the folder name as a prefix

**Example:** For folder `SUB-123-schema`, valid files are:
- `SUB-123-schema.xml`
- `SUB-123-schema-v2.xml`

## Workflow

The repository includes a GitHub Actions workflow that automatically validates changesets:

- **Trigger:** Runs on pull requests that modify files in the `db/` directory
- **Validation:** Checks all newly added files against naming conventions
- **Enforcement:** Fails the PR if any files violate the naming rules
- **Feedback:** Provides clear error messages indicating what naming requirements were not met

## Validation Rules

The workflow validates:

1. ✅ Folder names match the pattern `SUB-####-description`
2. ✅ Files are XML format
3. ✅ Files begin with their parent folder name

**Example validation results:**
- ✅ `db/SUB-123/SUB-123.xml` → PASS
- ✅ `db/SUB-123-users/SUB-123-users-schema.xml` → PASS
- ❌ `db/SUB-123/schema.xml` → FAIL (file doesn't start with folder name)
- ❌ `db/invalid-folder/file.xml` → FAIL (folder doesn't match pattern)
- ❌ `db/SUB-123/file.txt` → FAIL (not an XML file)

## Repository Structure

```
test_folder_naming_enforcement/
├── .github/
│   └── workflows/
│       └── check_changeset_naming.yml    # GitHub Actions workflow
├── db/                                    # Changeset directory
│   └── SUB-###-description/              # Changeset folder
│       └── SUB-###-description.xml       # Changeset file
└── README.md                             # This file
```

## Usage

### Adding a Changeset

1. Create a new folder in `db/` following the naming convention:
   ```
   db/SUB-123-your-description/
   ```

2. Add your XML file(s) with the same prefix:
   ```
   db/SUB-123-your-description/SUB-123-your-description.xml
   ```

3. Submit a pull request with your changes

4. The workflow automatically validates your submission

5. Fix any validation errors if needed and push updates

## Workflow File

See [`.github/workflows/check_changeset_naming.yml`](.github/workflows/check_changeset_naming.yml) for the complete validation logic.

## Notes

- The validation only applies to **newly added files** in pull requests
- Files that already exist in the base branch are not re-validated
- Empty additions (no new files in `db/`) pass validation automatically
