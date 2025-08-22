Step 1. Install Bundler 2.5.x in your current Ruby

Run:

gem install bundler -v 2.5.21


(You can also do gem install bundler -v "~> 2.5" if you want the latest 2.5.x.)

This will place the bundle executable into your Ruby’s bin folder.

🔹 Step 2. Use that version to regenerate Gemfile.lock

Now that bundler is installed, regenerate your lock file:

bundle _2.5.21_ install


This will create a new Gemfile.lock that points to BUNDLED WITH 2.5.21 instead of 2.7.1.

🔹 Step 3. Verify

Check the bottom of Gemfile.lock. It should look like:

BUNDLED WITH
   2.5.21

🔹 Step 4. Commit + Push
git add Gemfile.lock
git commit -m "Fix Gemfile.lock for GitHub Pages Ruby 3.1"
git push


Error: 2
Your bundle only supports platforms ["x64-mingw-ucrt"] but your local platform
is x86_64-linux. Add the current platform to the lockfile with
`bundle lock --add-platform x86_64-linux` and try again.
