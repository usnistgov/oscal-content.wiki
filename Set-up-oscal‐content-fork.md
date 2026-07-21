This page contains steps to set up your oscal-content fork.

# Steps
1. Fork [oscal-content](https://github.com/usnistgov/oscal-content/fork)
<img width="832" height="529" alt="image" src="https://github.com/user-attachments/assets/4288470a-12a5-4c57-a71e-45f86ceb29de" />

* Under "Owner" - select yourself
* Box that says "Copy the main branch only" - uncheck the box (copy all branches)

2. Open Terminal and clone your fork to your device locally

3. Set up the upstream repo with the NIST oscal-content repo
```shell
git remote add upstream https://github.com/usnistgov/oscal-content.git
```

4. Make sure you’re in the top level of oscal-content. Initialize the OSCAL submodule with:
```shell
git submodule update --init
```

5. `cd build/oscal`

6. Run `git status` to see the hash that the oscal submodule is set to

7. Go to the [OSCAL release page](https://github.com/usnistgov/OSCAL/releases) and check that the hash matches the latest version of OSCAL

8. Make sure you’re in the oscal submodule directory. Initialize the remaining submodules with:
```shell
git submodule update --init —recursive
```

9. Go back to `build/`

10. `make dependencies`

11. `make artifacts`


# Errors when running make
After resolving the error with the solutions listed below, run `make dependencies` or `make artifacts` again to verify fix.

## xmllint command not found
### Debian-based
```shell
apt-get install libxml2-utils
```

### Mac
```shell
brew install libxml2
```

## mvn is not installed

### Mac
```shell
brew install npm
```

## yq: cannot execute binary file
The yq binary file is automatically created when `make dependencies` is called. This error means it doesn't match your computer's architecture.

### Mac
```shell
brew install yq
```
