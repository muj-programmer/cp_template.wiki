# Fix Error

If you get this __error__, then you have come to the right page.

```bash
usage: create_solution_file.py [-h] [-s SYMBOL] dir file
create_solution_file.py: error: provide comment symbol for `.cpp` extension through [-s] flag
```

It's easy to fix this error, but before that let me tell why you got this error.

In `tools/constants.py` you can find these variables, These are your __default programming language__ preferences.
You can change them to your requirements.

```python3
# programming lang
LANG_EXT = 'py'
LANG_COMMENT_SYMBOL = '#'
```

But if you want to use `python` as your default language and want to create a solution in a different language, Then use `--symbol` or `-s` optional flag and give it the comment symbol for that language.

__For Example__

```bash
csf codechef/beginner FIRST.cpp --symbol //
```
__Note:__ make sure you use the **right comment symbol** for the language extension.

