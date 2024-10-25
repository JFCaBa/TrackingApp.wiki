# **How to Contribute to TrackingApp**

We welcome contributions to improve the TrackingApp! Whether it’s fixing bugs, enhancing features, or optimizing performance, your contributions are valuable. Follow this guide to understand how you can contribute effectively.

---

### **1. Fork the Repository**

To start, fork the TrackingApp repository to your own GitHub account. This creates a personal copy where you can make changes without affecting the original project.

1. Go to the [TrackingApp GitHub Repository](https://github.com/JFCaBa/TrackingApp).
2. Click on the **Fork** button at the top right corner of the page.
3. You now have a forked version under your GitHub account.

---

### **2. Clone the Repository**

Next, clone your forked repository to work on the project locally.

1. In your GitHub fork, click on the **Code** button and copy the repository URL.
2. Open a terminal, navigate to the folder where you want to store the project, and run:
   ```bash
   git clone [your-forked-repository-url]
   ```
3. Change to the project directory:
   ```bash
   cd TrackingApp
   ```

---

### **3. Set Up a New Branch**

Before making any changes, create a new branch to keep your modifications separate from the `main` branch. This will make it easier to submit specific updates.

1. Run the following command to create and switch to a new branch:
   ```bash
   git checkout -b your-branch-name
   ```
   **Naming Convention**: Use descriptive branch names like `feature-new-map-view` or `bugfix-location-accuracy`.

---

### **4. Make and Commit Changes**

Now it’s time to make your changes. Edit files, add new code, or make adjustments as necessary. Once you’re satisfied:

1. **Stage Your Changes**: Add the files you modified with:
   ```bash
   git add .
   ```
2. **Commit Your Changes**: Write a meaningful commit message describing the changes.
   ```bash
   git commit -m "Brief description of changes"
   ```

---

### **5. Push Changes to GitHub**

Once you’ve committed your changes, push them to your forked repository on GitHub:

```bash
git push origin your-branch-name
```

---

### **6. Create a Pull Request**

To merge your changes into the main repository, create a pull request (PR):

1. Go to your forked repository on GitHub.
2. Select the branch you pushed your changes to.
3. Click **Pull Request**, then **New Pull Request**.
4. Add a title and detailed description explaining the purpose of your changes.
5. Submit the PR. The maintainers will review your contribution and provide feedback or merge it.

---

### **7. Contribution Guidelines**

To maintain code quality and consistency, please adhere to the following guidelines:

- **Code Style**: Follow the existing code style and structure. Refer to the [Style Guide](style-guide.md) for specifics.
- **Documentation**: Update or add documentation if your changes affect existing functionality or introduce new features.
- **Testing**: Ensure your changes are tested and do not break existing functionality. Provide test cases if applicable.

---

### **8. Code of Conduct**

We strive to maintain a welcoming and inclusive community. By contributing to this project, you agree to uphold our [Code of Conduct](code-of-conduct.md), ensuring respect and professionalism in all interactions.

---

### **Conclusion**

Thank you for contributing to TrackingApp! Your efforts help improve this project for everyone. We look forward to your pull requests and contributions. For further assistance, feel free to reach out via GitHub discussions or issues.
