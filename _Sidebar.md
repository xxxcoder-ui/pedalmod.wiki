Download
# Create a folder
$ mkdir actions-runner && cd actions-runner
# Download the latest runner package
$ curl -o actions-runner-osx-x64-2.320.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.320.0/actions-runner-osx-x64-2.320.0.tar.gz
# Optional: Validate the hash
$ echo "11e610adc1c3721a806d2a439d03d143cceeda7a63e794bfe75b45da55e308df  actions-runner-osx-x64-2.320.0.tar.gz" | shasum -a 256 -c
# Extract the installer
$ tar xzf ./actions-runner-osx-x64-2.320.0.tar.gz
Configure
# Create the runner and start the configuration experience
$ ./config.sh --url https://github.com/xxxcoder-ui/pedalmod --token AOZUFQUWLD6FGIIGUTOYGCTHIF2VY
# Last step, run it!
$ ./run.sh
Using your self-hosted runner
# Use this YAML in your workflow file for each job
runs-on: self-hosted
![1000034622](https://github.com/user-attachments/assets/e33993e0-299f-42fc-b68e-e2d77a2e0672)
