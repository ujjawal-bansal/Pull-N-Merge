# Pull-N-Merge

A hands-on Git and GitHub workshop. Practise contributing a file through a fork, a branch and a pull request.

![Workshop image](https://user-images.githubusercontent.com/51405870/195531653-831ede11-a99d-4db8-9c85-d7b719f369b8.png)

## Make your first contribution

1. Fork [ElixirTechCommunity/Pull-N-Merge](https://github.com/ElixirTechCommunity/Pull-N-Merge) to your account. If you already have a fork, use that copy.
2. Replace `YOUR_USERNAME` with your GitHub username. Clone your fork and create a branch.

   ```bash
   git clone https://github.com/YOUR_USERNAME/Pull-N-Merge.git
   cd Pull-N-Merge
   git switch -c add-introduction
   ```

3. Create a text file in the repository root with a short introduction. For example, Abc Def would create `abc_def.txt`. Substitute your own filename below.

   ```bash
   git add abc_def.txt
   git commit -m "Add my introduction"
   git push -u origin add-introduction
   ```

4. On GitHub, open a pull request from your fork's `add-introduction` branch to the workshop repository's `main` branch. Check that the diff includes only your file.
