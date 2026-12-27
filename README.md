# T4X Game Hub — iPhone-only build route

This is a complete minimal Xcode project plus a GitHub Actions workflow.
It builds an **unsigned IPA** in GitHub's macOS runner. An unsigned IPA is not installable directly; import it into E-Sign and sign it using a certificate/profile that you are authorized to use.

## Upload from iPhone
1. Download and extract this ZIP in the iPhone Files app.
2. In Safari, open github.com and sign in.
3. Create a new **public or private** repository named `T4X-Game-Hub`.
4. Use **Add file → Upload files** and upload the contents of this extracted folder (including the hidden `.github` folder; if GitHub's mobile uploader hides it, use GitHub's web desktop mode or create `.github/workflows/build.yml` in the repository using Add file → Create new file).
5. Commit the files.
6. Open the repository's **Actions** tab, choose **Build T4X Game Hub (unsigned)**, tap **Run workflow**.
7. When it finishes, open the run and download the `T4X-Game-Hub-unsigned-IPA` artifact.
8. Open that IPA in E-Sign and sign it with your own valid signing certificate and provisioning profile.

No Apple ID password, certificate, or private key should be shared with anyone. Do not install certificates from strangers.
