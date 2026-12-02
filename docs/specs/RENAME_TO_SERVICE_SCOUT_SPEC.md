# Specification: Full Clean Rename — `Net-Services` $\rightarrow$ `Service-Scout` (Option 2)

> **Prerequisite:** Rename the GitHub repository in GitHub Settings (`Settings -> General -> Repository name`) from `Net-Services` to `Service-Scout`, and update the local git remote:
> ```bash
> git remote set-url origin git@github.com:Tom-McGuire/Service-Scout.git
> ```

---

## 1. Naming Mapping

| Item | Old Value | New Value |
| :--- | :--- | :--- |
| **Display Name** | `Net Services Suite` / `Net Services` | `Service Scout` |
| **Top Bar Title** | `NET SERVICES` | `SERVICE SCOUT` |
| **GitHub Repo** | `Tom-McGuire/Net-Services` | `Tom-McGuire/Service-Scout` |
| **Dart Package (`pubspec.yaml`)** | `net_services` | `service_scout` |
| **Executable / Binary Name** | `net_services` | `service_scout` |
| **App / Bundle ID** | `...net_services` | `com.tommcguire.service_scout` (match existing prefix) |
| **User Manual URL** | `.../Net-Services/blob/main/USER_MANUAL.pdf` | `.../Service-Scout/blob/main/USER_MANUAL.pdf` |

---

## 2. Implementation Checklist

1. **Dart Package & Imports**:
   - Update `name: service_scout` in `pubspec.yaml` and update the description.
   - Replace all `package:net_services/` imports across `lib/` and `test/` with `package:service_scout/`.
   - Run `flutter pub get`.
2. **UI Branding & Documentation**:
   - Update `MaterialApp.title`, Top Control Bar title/subtitle, Demo Walkthrough copy, Help/About dialogs, and `USER_MANUAL.pdf` URL (`https://github.com/Tom-McGuire/Service-Scout/blob/main/USER_MANUAL.pdf`).
   - Update `README.md` and `USER_MANUAL.pdf` (if already generated).
3. **Desktop Platform Packaging**:
   - **Linux**: `linux/CMakeLists.txt` (`BINARY_NAME`, `APPLICATION_ID`), `linux/my_application.cc` (window title), and any `.desktop` packaging scripts.
   - **Windows**: `windows/CMakeLists.txt`, `windows/runner/main.cpp` (window title), `windows/runner/Runner.rc` (`FileDescription`, `ProductName`, `InternalName`, `OriginalFilename`), and `windows/installer/*.iss` (Inno Setup app name, output filename, executable name).
   - **macOS**: `macos/Runner/Configs/AppInfo.xcconfig` (`PRODUCT_NAME`, `PRODUCT_BUNDLE_IDENTIFIER`).
4. **CI / Release Workflows**:
   - Update `.github/workflows/release.yml` (and `ci.yml` if applicable) so built Windows/Linux/macOS zip, `.deb`, and Inno Setup installer filenames use `service_scout` / `Service-Scout`.
5. **Verification**:
   - Search codebase for remaining `net_services` / `Net Services` strings.
   - Run `flutter analyze` and `flutter test` with zero errors.
