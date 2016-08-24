# How to Fork:
First, manually create new repo named `<DEST>` on GitHub. Then:
```sh
git clone --bare https://github.com/donald-pinckney/homework-test
cd homework-test.git
git push --mirror https://github.com/donald-pinckney/<DEST>
cd ..
rm -rf homework-test.git
git clone https://github.com/donald-pinckney/<DEST>
```