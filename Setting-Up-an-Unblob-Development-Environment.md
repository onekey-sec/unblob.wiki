This is a guide to setup a developer environment in order to contribute new handlers, extractors, documentation, and fixes to unblob. If you just want to use it, we recommend you to follow the steps detailed in our [Installation Guide](#TODO)

## Assumptions

- You are running on a Linux based system
- You have created a Github account and associated a public SSH key with it
- You are familiar with git

## Set up your local copy of the repository

You will need to use Github to create a fork for your contributions and receive the latest updates from our repository.

1. Login to Github and click the "Fork" button in the top-right corner of the [unblob](https://github.com/onekey-sec/unblob) repository.

1. Clone you fork onto your local machine:

```sh
export GITHUB_USERNAME=YOUR_USERNAME_FOR_GITHUB
export GITHUB_EMAIL=YOUR_EMAIL_ADDRESS_FOR_GITHU
git clone git@github.com:$GITHUB_USERNAME/unblob.git
cd unblob
```

3. If you encounter a "permission denied" error on the above command, research the error message. If there isn't an explicit reason given, confirm that your [Github SSH key is configured correctly](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/). You will need to associate your [public SSH key](https://help.github.com/articles/generating-ssh-keys/) with your GitHub account, otherwise if you set up a SSH key and don't associate it with your GitHub account, you will receive this "permission denied" error.

4. To receive updates, you will create an `upstream-main` branch to track the onekey-sec remote repository, alongside your master branch which will point to your personal repository's fork:

```
git remote add upstream git@github.com:onekey-sec/unblob.git
git fetch upstream
git checkout -b upstream-main --track upstream/main
```

5. Configure your Github username, email address, and username. Ensure your user.email matches the email address you registered with your Github account.

```
git config --global user.name "$GITHUB_USERNAME"
git config --global user.email "$GITHUB_EMAIL"
git config --global github.user "$GITHUB_USERNAME"
```

## Install Python

unblob requires Python version 3.6 or above. Make sure that this version is installed on your system.

## Install Poetry

Follow the instructions on poetry [website](https://python-poetry.org/docs/) to install the latest version. On a Linux system, poetry can be installed with the following command:

```console
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python -
```

## Install Rust

unblob has an optional Rust extension for performance intensive processing. Building it is entirely optional and requires
`[rustup](https://rustup.rs/)` to be installed on the host system. Run `UNBLOB_BUILD_RUST_EXTENSION=1 poetry install` to build and install the extension. Set `RUST_DEBUG=1` to build it in debug mode.

To install rustup, check their documentation or execute the following command:

```console
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Setup Git LFS

We have big integration files in the `tests/integration` directory, we are using [Git LFS to track them](https://git-lfs.github.com/). You need to install Git LFS first to be able to run the whole test suite:

```console
$ sudo apt install git-lfs
$ git lfs install
```

If you have cloned the repository prior to installing Git LFS, you
need to run the following commands once:

```console
$ git lfs pull
$ git lfs checkout
```

After you installed Git LFS, you can run all tests, with
`python -m pytest tests/` in the activated virtualenv.

## Install Dependencies

We are using [poetry](https://python-poetry.org/) to manage dependencies.

`poetry install` will install all required dependencies in a virtualenv.


## Setup Pre-commit Hook

We are using [pre-commit](https://pre-commit.com/) to run checks. You must install it and run the following command within your local copy of the repository:

- `pre-commit install` makes the pre-commit run automatically
  during git commits with git hooks.
- `pre-commit run --all-files` runs the pre-commit for everything.

