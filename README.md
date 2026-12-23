# PolySEM 1.0.0

PolySEM runs PLS-SEM, consistent PLS, CB-SEM and SAM on the researcher's computer.
Project files include the data, model, analysis settings and results. Keep them private.
This source package includes Windows and macOS build instructions, examples and tests.

## Upload the project to GitHub

1. Extract the download once. Find the folder named **PolySEM-Source**. Keep all 74 files inside it. The small archive in the packaging folder preserves retired build scripts and can stay closed.
2. Open your **PolySEM** repository. Select **Add file → Upload files** and drag the **PolySEM-Source** folder onto the page. Commit it to the default branch. In **Code**, confirm that **PolySEM-Source/polysem_app.py** is present.
3. Open your existing PolySEM workflow in **.github/workflows**. It may be named **build.yml** or **main.yml**. Use the pencil to replace its entire contents with the text from **PolySEM-build.yml**, then commit. If there is no workflow, select **Add file → Create new file** and enter **.github/workflows/build.yml**. Use just one active PolySEM build workflow.
4. Open **Actions → Build PolySEM** and select the newest run after both commits. Uploading the folder can trigger the older workflow before you replace it. Use the new run for the revised workflow.
5. For a manual build choose **Run workflow**. Choose **Windows**, **Mac Apple Silicon**, **Mac Intel**, **Both Macs** or **All**. Windows runs automatically on pushes to main or master. Each platform has an independent job.
6. After the desired job passes, open the run summary and scroll down to **Artifacts**. Download **PolySEM-1.0.0-Windows** for Windows Setup and the portable ZIP. The Mac downloads contain a PKG and a DMG. The workflow does not publish releases.

The workflow prefers the extracted **PolySEM-Source** folder over any older source files or archives in the repository. No earlier ZIP is needed. Keep your own project data out of the repository.

If you use GitHub Desktop, copy the contents of the extracted package to the repository root, including **.github/workflows/build.yml** and **PolySEM-Source**. Commit and push. If you already use a different workflow filename, update that one instead of adding a second workflow.

### If a job turns red

Open that platform’s job and expand the first red step. Save its exact error and the lines immediately above it. When the runner can still upload, the **diagnostics** artifact lists the step outcomes and a link to the run. If packaging never started, there is no installer to download. A file labelled **UNVERIFIED** is for troubleshooting only. Do not distribute files from a failed job.

The workflow runs the source tests, builds each app, and exercises the packaged analysis engine without opening a file chooser. It uploads the packages before the window and installation checks. The desktop check is time-limited and optional because some runners have no interactive display. Check its result in the log. The installer and upgrade checks remain required where applicable.

### Optional update notifications

A private build works offline without an update repository. To enable notifications, create a separate public GitHub repository for binary releases. In your private source repository open **Settings → Secrets and variables → Actions → Variables → New repository variable**. Name it **POLYSEM_UPDATE_REPO**. Enter **owner/repository**, for example **ExampleOrg/PolySEM-Releases**, without a URL, token or trailing slash. Rebuild after changing it. A public source build defaults to its own repository.

| Platform | Distribute for installation and upgrades |
| --- | --- |
| Windows x64 | PolySEM-1.0.0-Setup-windows.exe |
| Apple Silicon Mac | PolySEM-1.0.0-mac-AppleSilicon.pkg |
| Intel Mac | PolySEM-1.0.0-mac-Intel.pkg |

The portable ZIP and DMGs support manual copying. They cannot automatically remove another copy. The Mac job also records the minimum OS inferred from the bundled binaries.

### Release and update procedure

1. Sign and test the installers before distribution. On the public release repository choose **Releases → Draft a new release**. Use the tag **v1.0.0**. Attach the three installers individually using the exact names above. Include release notes, mark the release as latest and publish when ready. Never upload the private source or research projects to the public channel.
2. Give beta users the matching installer once. The original beta has no update checker.
3. For a future release change the version in **polysem/__init__.py** to a higher three-part number, such as **1.0.1**. Rebuild and test. Publish the new files with the matching tag **v1.0.1** on the same channel. The UI version and installer names are generated from the Python version. Keep the Windows AppId, macOS identifiers and repository stable.
4. Test from an older installed copy. Select **Updates**, confirm the offered version, download and verify that the correct installer appears. Try a second check after installing and verify that you can reopen a saved project.

PolySEM checks the GitHub latest-release endpoint at startup and every 24 hours while open. The author can also press **Updates**. A newer stable matching installer generates an in-app notification. **Later** dismisses it. **Download update** retrieves the platform-specific file, verifies the expected length and GitHub SHA-256 digest, then shows it in Downloads. Save work, quit and open the installer to approve installation. The app never silently runs downloaded code. Checks require internet access. GitHub receives ordinary network request metadata. Survey data, models and project files remain on the computer.

The digest guards against damaged or mismatched downloads. It comes from the same account as the release, so protect that account and sign distributed installers. A private release, missing digest, unpublished draft, changed asset name or unavailable network can prevent an update. No publisher credentials are embedded in PolySEM.

### Replacement and projects

- Windows Setup reuses the original Inno Setup AppId and installation directory. Install under the same Windows account, privilege scope and location. The path may still contain the word Beta. Setup replaces the executable and shortcuts. The separate NSIS beta is retired through its registered uninstaller only for a matching default per-user installation with standard privileges.
- The macOS package upgrades /Applications/PolySEM.app. It moves the identified /Applications/PolySEM Beta.app with bundle ID com.acpublishers.polysem.beta out of Applications to a temporary, disabled backup on the target volume. An administrator may need to approve installation.
- Custom paths, portable copies, other accounts and unrecognized builds may remain. Verify the new version before removing them manually. Back up work before upgrading. The normal project directory is **Documents/PolySEM Projects**. Autosave and recent-project information use the existing **.polysem** directory in the user's home folder.
- Existing projects containing text categories can still be opened. Model-only projects require a matching data file. Apply the import rules below to new data.

## Closing a project

In the desktop app, the window close button and **Quit PolySEM** both check for unsaved data, model edits, analysis settings and new results.

- **Save** writes the project and closes it after confirmation. For a new project, choose the file location. Cancelling that dialog or encountering a write error leaves the project open. Use **Save As** to try another folder.
- **Don’t save** discards the latest changes and leaves any previously saved project file intact.
- **Cancel** or **Escape** returns to the project. Repeated close clicks cannot open multiple prompts.

Let a running analysis finish or choose **Stop** before closing. A browser tab may display the browser’s own leave-page warning. Choose **Quit PolySEM** in the app to see all three choices. Forced termination or loss of power can bypass the prompt. If a recovery copy is available, use **Restore** when the app starts again.

## First analysis

1. Choose **Data format & template** on the start screen for a downloadable CSV layout. Replace the example rows with actual responses. Alternatively, load **examples/sample.csv** to practice with 300 rows.
2. Choose **Auto-Detect Constructs**. In the practice data draw TR → SA, SA → LO, TR → LO and PE → LO. Use the blue arrow handle or Connect Mode. Keep Age and Gender separate from the indicators. The supplied examples use numeric category codes, with Male coded 1 and Female coded 2 in these files only.
3. Choose **Run Algorithm**. Measurement results appear together, starting with reliability when supplied by the estimator. Scroll for HTMT, loadings, weights, VIF, cross-loadings and other available tables. Use the stage switch for higher-order models. SAM has a different output set. Use **Bootstrapping** for inference.
4. Choose **Measurement Excel** for the displayed stage or **Full Excel** for all results. **Export to Excel** also offers screening and a single-table selector. Each file includes a summary sheet. Rerun after changing settings or the model.
5. Save a project with Ctrl+S or Cmd+S. Use **Save As** before trying alternative specifications.

### Survey file requirements

- Load the first worksheet of a macro-free Excel **.xlsx** workbook or a UTF-8 **.csv** file. CSV separators can be commas, semicolons or tabs. Save older Excel files as .xlsx first. Allow up to 60 MB per request, 200 MB expanded workbook size and five million cells per data sheet.
- Use one header row and one respondent per subsequent row. Provide at least two columns and five respondent rows. An analysis may require substantially more usable observations.
- Measurement codes must start with an English letter and end in a digit, using at most 32 letters, digits or underscores. For automatic grouping, use letter prefixes and consecutive numbers, such as AI1, AI2, AI3, CA_1 and CA_2. Headings must be unique even when capitalization differs.
- Optional numeric metadata may use ID, Age, Gender, Sex, Group, Team, Wave, Tenure, Country, Industry, Education, Income, Size, Region, Sector or Cluster. Other fields can use numbered codes. Keep your own codebook for category values.
- Use finite numbers or blank cells. Reverse-score items as required by the instrument. Replace text labels with known numeric codes. Paste formulas as values, remove empty rows and columns, avoid thousands separators and use a consistent decimal convention. Do not use missing-value numbers such as 99 unless you intend them to count as real answers.
- The import dialog identifies problematic cells and leaves the current data in place when validation fails. Select the file again after correcting it. Project files use **Open Project**.

### Non-response screening

Under **Settings → Non-response bias check**, select an unused response-wave column coded 1 for early and 2 for late. Alternatively select the first and last thirds or halves **only when the rows are chronological**. The middle remainder is omitted. The check defaults to off for new imports. Run the model, then use **Non-response** or the screening workbook.

PolySEM uses two-sided Welch tests for early minus late means. It uses complete original responses within each reflective block to compute unweighted item means before model imputation. Use aligned scales. Formative indicators are compared individually. Controls are excluded. Results show sample sizes, means, differences, individual 95% confidence intervals, degrees of freedom, raw p values and Holm-adjusted p values across estimable comparisons. A flag means adjusted p < .05. Missing or constant groups can prevent a test. Interpret estimates and intervals alongside sample sizes.

This is a response-timing diagnostic. It assumes late respondents may resemble nonrespondents. A difference can have other causes and a non-significant result cannot establish absence of bias. Where possible compare respondents with sampling-frame benchmarks or follow up with a sample of nonrespondents. Common-method diagnostics remain available separately in Data Screening.

Method references include Armstrong and Overton (1977), *Estimating Nonresponse Bias in Mail Surveys*, Journal of Marketing Research 14, 396–402, and [Lahaut et al. (2003)](https://pubmed.ncbi.nlm.nih.gov/12634259/) on the limitations of response-wave comparisons. The implementation uses [SciPy's independent-samples test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) with unequal variances.

## Local development and verification

Use Python 3.12 in a clean virtual environment. For the source app run the following commands from inside the **PolySEM-Source** folder.

~~~sh
python -m pip install -r requirements.txt
python tools/build_ui.py
python polysem_app.py
~~~

Set **POLYSEM_BROWSER=1** to use a web browser, or **POLYSEM_NO_BROWSER=1** for a local server only. For a native build install PyInstaller 6.22.3 and use **python packaging/build_app.py** with **POLYSEM_UPDATE_REPO** set. Windows Setup needs Inno Setup 6 with x64compatible support. On Mac use **bash packaging/mac_packages.sh** in a clean environment before packaging. The old cross-build scripts under packaging/legacy_linux_build are retained only for historical reference.

Windows signing requires a publisher's code-signing process. The Mac workflow accepts a base64-encoded PKCS#12 bundle containing the Developer ID Application and Installer identities and private keys via the **MACOS_CERTIFICATE** secret. Set **MACOS_CERTIFICATE_PWD**, **MACOS_SIGN_IDENTITY** and **MACOS_INSTALLER_IDENTITY**. For notarization also provide **APPLE_ID**, **APPLE_TEAM_ID** and **APPLE_APP_PASSWORD** as secrets. Without those credentials the package is for testing and OS trust checks may block installation.

~~~sh
python tests/test_smoke.py
python tests/test_regression.py
python tests/test_beta.py
python tests/test_release.py
python tests/test_close.py
python validation/lavaan/compare.py
~~~

For the optional browser integration test start an isolated server with an empty test home. In a separate terminal install Playwright and Chromium, then run **python tests/browser_check.py**. Set **POLYSEM_URL** if the port differs from 8765. This test loads synthetic data into the active local session. Use a dedicated test session.

See **VERIFICATION.md** for the test scope of this source package.
