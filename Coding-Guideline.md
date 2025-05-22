# Coding Guidelines

These guidelines should be followed by any t8code developer or contributor.
Please also see the other articles in the developer guidelines:

> [Tips](https://github.com/DLR-AMR/t8code/wiki/Tips)  
> [Debugging with gdb](https://github.com/DLR-AMR/t8code/wiki/Debugging-with-gdb)  
> [Debugging with valgrind](https://github.com/DLR-AMR/t8code/wiki/Debugging-with-valgrind)  
> [Test driven development](https://github.com/DLR-AMR/t8code/wiki/Test-driven-development)  
> [Testing with GoogleTest](https://github.com/DLR-AMR/t8code/wiki/Testing-with-GoogleTest)  

## Contributing

### General info

If you plan a large contribution we encourage you to contact us beforehand by creating a new "Feature request" issue and discussing the implementation with us. This way we can guarantee a quick code review process.

### Pull requests

We welcome all contributions to our library.
For a successful contribution to `t8code` we ask you to open up a draft pull request ([Draft PR](https://github.blog/2019-02-14-introducing-draft-pull-requests/)) into https://github.com/DLR-AMR/t8code/ as soon as you start implementing. If you already have a suitable reviewer in mind, integrate him or her into the development process as early as possible.
That way we can give you tips and discuss your implementation while you are working on it and hopefully avoid big changes in your code after a lot of work has already been done. 

Typically, the workload of the review process grows disproportionately with the size of the PR. To avoid big PRs, it is good practice to separate your work into multiple smaller PRs. For example, you can post a first PR for new interface/function declarations and a second PR for implementations (which you may again split into smaller PRs). 

Use the label "Follow-up PR" to mark it as a piece of your contribution. Use the same name of your branches and an increasing number to show that the PRs are related (for example: "`my_new_feature [2/n]`" for the second PR of `n` for a new feature).

### Review Process

As soon as one of the development team has been assigned responsible for your PR the review process starts. Some improvements will be suggested by our [indentation](https://github.com/DLR-AMR/t8code/wiki/Coding-Guideline#indentation) and [spell-checking](https://github.com/DLR-AMR/t8code/wiki/Coding-Guideline#spell-checking) workflow, some by us and maybe we want to further discuss a detail of your contribution. 

After the first remarks have been made you will be assigned again to the PR and you can respond to all comments and suggestions. When you are done please remove yourself as an assignee and assign the reviewer again, so that they will be notified again.

We hope to ensure an efficient review process that way.

### Licensing

Contributors are required to put their contributions under the FreeBSD license. To do so, add a file `doc/author_NAME.txt` with the content "I place my contributions to t8code under the FreeBSD license. FIRSTNAME LASTNAME \<EMAIL\>"

## Indentation

`t8code` comes with its own indentation script `t8indent` that you should use to indent all code files.
You find it in the `scripts` folder of the main repository.

In order to indent a file `src/t8_foo.c`, call

```bash
$ ./scripts/t8indent src/t8_foo.c
```

Sometimes the indentation script cannot indent a part of the code properly, or produces ugly results.
So you need to double-check the file after indentation.
If you encounter a piece of code that is not indented properly, you can use the `/* clang-format off */` and `/* clang-format on */`
comments to deactivate indentation for a part of the code:

```C++
/* clang-format off */
/* Now the code here will be left unchanged by t8indent */

/* clang-format on */

/* The code here will be indented by t8indent */
```

You can `grep` the code base for these keywords in order to see some of the fails of `t8indent`.

Additional scripts to help with indentation, can be found in the `scripts` folder, see also the corresponding [README file.](https://github.com/DLR-AMR/t8code/tree/develop/scripts#readme)

## Spell checking

There is a spell checking CI workflow. To satisfy all its needs, we provide a spell checking script `scripts/t8spell_check_and_indent`.
This script checks all local files for spelling mistakes and, if wanted, also corrects them and indents files afterward.
The script can be executed from every path in the git repository.
If there are false positives it may be useful to add them to our list of exceptions [`.typos.toml`](https://github.com/DLR-AMR/t8code/blob/main/.typos.toml). More information about the spell checker can be found here: https://github.com/crate-ci/typos

### Git indentation and spell checking workflow

We provide a git hook that automatically prevents you from committing unindented files or files with typos.
You should install this commit hook by linking it to the `.git/hooks` directory. (By linking rather than copying, you are sure to always use the latest version of the commit hook.) You can create a symbolic link like this:

```bash
$ ln -sr ./scripts/pre-commit .git/hooks/.
```

If you now try to commit an unindented file, you will get a message such as this one:
```bash
$ git add src/t8_foo.c
$ git commit -m 'A useful commit message'
Checking file src/t8_foo.c
File src/t8_foo.c is not indented.
```
So now we need to indent the file.

```bash
$ ./scripts/t8indent src/t8_foo.c
```

Check the changes and add them. We can use the `git add -p` feature for this:
```bash
$ git add -p ./src/t8_foo.c
```

It is important that you do not mix indentation of code that has nothing to do with your actual
commit into the commit.
So make sure to only include those indented parts of the code you are currently editing into the commit.

If you are finished with your commit and there are still indentation changes left, you can commit them all together
in a single indent commit.

Let us do a quick example. Suppose we added a function `foo` to `t8_foo.c`, but other parts of the file are unindented
(of course not you, but other developers, are to blame for this shameful error ;) ).

```bash
# Add your changes to the commit
$ git add src/t8_foo.c
# Try to commit your changes
$ git commit -m 'Added function foo to t8_foo.c' # Please use a more descriptive commit message
Checking file src/t8_foo.c
File src/t8_foo.c is not indented.
# Indent the file
./scripts/t8indent src/t8_foo.c
# Add the changes to the foo function part to our commit
git add -p # Now interactively accept only the changes to the foo part
# Commit again, this time it should work
$ git commit -m 'Added function foo to t8_foo.c'
# Now add the other changes of indent
$ git add src/t8_foo.c
# And commit them as an indentation commit
$ git commit -m 'Indented t8_foo.c'
```

Despite all effort, the indentation hook sometimes just won't work properly; see also the page on [Know issues with indent](https://github.com/holke/t8code/wiki/Known-issues-with-the-indent-script).
If you really need to commit code that does not pass the indent test, using `INDENT-OFF/ON` fails, and you know what you are doing, you can use `git commit --no-verify`.



## Comments

We prefer C++-style comments.
```C++
// Some comment.
```

C-style multiple line comments are still permitted, if so desired.
```C++
/* Use this to comment a single line. */

/* Multiple line comments
 * should start each line with a '*'
 * and end with a new line.
 */

/* Each comment line should start and end with a space. */
/*Because this looks ugly.*/
```

All comments should be written as complete sentences with appropriate
English grammar, correct spelling and proper punctuation. Again,
add margins (whitespaces) between the text and the comment markers.

```C++
// This is a comment written as a complete sentence, ending with a dot
// and keeping proper margins (one whitespace) after the comment markers.
```

Of course, short statements, resp. remarks, are also ok.

```C++
// Checking for xyz.
... some code ...
```

Every function should be well documented.
This includes a description of the function and of its parameters.

We stick to the Doxygen style, using `\param` followed by `[in]`, `[out]` or `[in,out]` 
to describe function parameters and `\return` to describe the return value.
Do this even in `.c` and `.cxx` files that are not compiled with Doxygen.

```C++
/**
 * Implements the integers identity function.
 * \param [in] x  The input value.
 * \return        The value \a x will be returned.
/*
int identity (int x) 
{
  return x;
}
```


## Memory handling

`t8code` implements its own memory handling routines.
To allocate and free memory, we use the `T8_ALLOC*` and `T8_FREE` macros.

All our code must be free of memory leaks. Check your code with `valgrind` and `valgrind --leak-check=full` for any memory leaks.


## Naming conventions

### Prefix

We use the prefix `t8` to indicate `t8code`'s namespace. Thus, every function, struct and class should have a `t8` prefix.

```C++
t8_foo (int x)
{
   /* Do something useful */
}

struct t8_struct
{
  int foo;
};
```

Functions that belong to a particular struct interface should all have the same prefix which should be related to the struct.

For example all functions in the forest API have `t8_forest` as a prefix.

### C++ specific naming conventions

For structs/classes/free (non-member) functions we keep the convention to adhere to the `snake_case` with a leading `t8_` prefix. 

Member functions and member variables use the `snake_case`, but without the `t8_` prefix (the t8-prefix is already in the class name).

Template parameters use the `CamelCase` with leading `T` for templates:
```C++
template <typename TType>
class t8_snake_case{
   void snake_case(const TType variable){
      return;
   }
   ...
   int fourty_two = 42;
};
```

### Naming scheme

We use the lowercase [snake_case](https://en.wikipedia.org/wiki/Snake_case) naming convention for functions, structs, classes and variable names:

```C++
t8_prefix_explanatory_name
```

For compiler macros, we use SCREAMING_SNAKE_CASE with all uppercase letters:

```C++
T8_MACRO_NAME
```

### Loop variables

As all variables loop variables should get an explanatory name.
Especially integer type loop variables should start with a small `i`, `j`, or `k`.

Good examples: `iface_number, jelement`

Bad example: `i`

## Debugging mode

The debugging mode (configure option `--enable-debug`) can and should be used to perform runtime checks.

You can recognize the debugging mode because the macro `T8_ENABLE_DEBUG` is set.

```C++
#if T8_ENABLE_DEBUG
/* Code that is only executed in debugging mode */
#endif
```

Debugging mode is not performance critical and you can use it for expensive checks.

Note, however, that these will not be executed in release mode (without `--enable-debug`), so it should only be used for code that is not required for the successful operation of t8code.

## Compiler Macros to activate or deactivate sections on compiler flags

Certain parts of t8code are only compiled when a specific compiler flag has been set, for example sections to write debug-output are only used if the flag `T8_ENABLE_DEBUG` is set.
Compiler Macros enabling/disabling sections of the code should always start with `T8_ENABLE_`. 
A code block should be encapsulated using `#if`, e.g.
```C++
#if T8_ENABLE_MPI
/* mpi-specific code here */
#endif
```
The script `scripts/check_macros.scp` can be used to check the correct usage of such compiler flags. If you have copied our pre-commit script it will check your code before commiting. 
We are aware that the current state of t8code does not always fulfill this condition yet, but it will. 


## Assertions

You can use assertions via the macro `T8_ASSERT (expr)`. This macro is only active in debugging mode.
If `expr` is true, nothing happens. If `expr` is false the code will abort and provide you with information where the abort occurred.

A typical usage of assertions is to check for implicit assumptions.
Consider a function `void t8_foo (t8_forest_t forest);` that operates on a forest, but requires the forest to be committed.
We can use `T8_ASSERT` to check the incoming argument in debugging mode.

```C++
void t8_foo (t8_forest_t forest)
{
  T8_ASSERT (t8_forest_is_committed (forest));
  /* Remaining code */
}
```
This will catch a misuse of the function in debugging mode (but not in release mode).

We recommend to use assertions frequently.

## Scope of variables

The scope of variables should be as small as possible.

Use
```C++
for (int level = 0; level < ...
```
instead of
```C++
int level;
/* Some Code */
for (level = 0; level < ...
```

## Constness and declaration of variable

Follow the rule "if a variable can be const then it should be const". Also, declare variables at best when they are used.

Use 
```C++
const t8_locidx_t num_elements = t8_forest_get_num_local_elements (forest);
```

instead of

```C++
t8_locidx_t num_elements;
/* Some Code */
num_elements = t8_forest_get_num_local_elements (forest);
```

It is also better to use multiple (const) variables than to reuse the same variable for multiple purposes.

Note, that this change is introduced quite recently to t8code and a lot of legacy code does not follow this convention yet.

## General rules

* Output parameters in function declarations should come after input parameters.

* Use a new declaration line for each variable, even if they are of the same type:
```C++
int foo;
int bar;
```
instead of
```C++
int foo, bar;
```

* Avoid "magic numbers". If you use a number as input that has a proper meaning that is not immediately clear from the context, give this variable a name. Either by using a constant variable or a preprocessor macro.
```C++
for (iface = 0; iface < T8_DTRI_NUM_FACES; ++iface) ...
```
instead of
```C++
for (iface = 0; iface < 3; ++iface)
```

* Avoid using non-standard datatypes like, for example, `uint`. Stick to the common identifiers like `int`, `uint32_t`, `double`, `size_t`, etc.

## Application Programming Interface (API)

In `t8code` we have internal APIs and public APIs. In general, most
rules apply for both kinds of API.

### Minimal API Surface
Every API design MUST aim for a minimal API surface without sacrificing on product requirements. API design SHOULD NOT include unnecessary resources, relations, actions or data. API design SHOULD NOT add functionality until deemed necessary ([YAGNI principle](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)).

Or in other words, add as few routines as possible in the header files and declare helper routines as `static`.
If in the future, a helper routine is needed elsewhere, move the declaration
into a header file.

### Robustness
Every API implementation and API consumer MUST follow Postel's law:

> Be conservative in what you send, be liberal in what you accept.
– [John Postel](https://en.wikipedia.org/wiki/Robustness_principle)

### Error handling

In general, we follow the principle that the caller of a function is responsible for handling errors.

For example if we ask for an element in the tree via `t8_forest_get_element_in_tree` and the element does not exist, then NULL is returned (this should be mentioned in the documentation of the function) and the calling party is responsible for handling the issue.

Handling the error may mean printing an error message, passing the error on to the calling function (i.e. via NULL return value or similar), or aborting the execution.

If an error occurs that requires abortion of the code, then use one of `SC_ABORT, SC_ABORT_F, SC_ABORT_NOT_REACHED` with an appropriate error message.

Additional error messages can be printed with the `t8_errorf` function.
