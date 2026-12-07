### Command Reference

```pyenv install 3.12.7     # Install a specific version of Python```

```pyenv versions          # Check exact installed version names (e.g., 3.12.7)```

```pyenv global 3.12.7     # Set 3.12.7 as your default pyenv version```

```pyenv version           # Verify which version is currently active```

# Install the target Python version first if it isn't in `pyenv versions`
```pyenv install 3.11.10```

# Create a virtualenv named `my-env` using Python 3.11.10
```pyenv virtualenv 3.11.10 my-env```

# Activate it in the current shell
```pyenv activate my-env```

# (Optional) Bind it automatically to your current project folder
```pyenv local my-env```