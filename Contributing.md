# How To Contribute to Jodag Library

Thank you for your interest in the Jodag project!  
We welcome your issues and pull requests. If you’d like to contribute, please follow the steps below.

---

## Note
- Use **JDK 17** or newer.
- Make sure all tests pass before submitting a PR.

---

### 1. Fork & Clone
Fork this repository and clone it to your local environment.

```bash
git clone https://github.com/<your-username>/jodag.git
cd jodag
```

### 2. Create a Branch
- Create a feature branch for new features or bug fixes.
```bash
git checkout -b feature/<issue-number>-<short-description>
```

### 3. Implement & Test
- Make your changes and ensure that all tests pass.
```bash
./gradlew build test
```

### 4. Commit Guidelines
- Write clear and meaningful commit messages.
> feat : add EmailGenerator <br>
fix : resolve Entity scanning issue <br>
docs : update README with usage guide

### 5. Open a Pull Request
- Push your changes to your forked repository.
- Open a Pull Request (PR) against the main branch.
- Provide a detailed description of your changes.
- Link related issues (e.g., Closes #123).

### 6. Address Code Reviews
- Incorporate feedback from reviewers and push your updates.
- The PR will automatically update with your new commits.