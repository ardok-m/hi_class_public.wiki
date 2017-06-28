# Code 3: `input.c`
based on https://lesgourg.github.io/class-tour/Tokyo2014/lecture6_input_module.pdf

The `input.c` module is incharged of reading the ini and precision files and
of setting to its default those not present in them. The functions that store
the default values are:

- `input_default_params`

- `input_default_precision`


To understand how `input.c` works let's follow the execution path.

## 1. `input_init_from_arguments(argc, argv, ...)`

1. Read the arguments passed to `./class`.

1. Check they are one (and only one) ini-file and at most one precision file.

1. And, in case `root = ` was not set in the ini-file, choose a defualt one.

1. It stores the file contents in a single structure `file_content`, `fc`. In
   particular, for a number `n`, `fc.name[n] = "variable_name"` and
   `fc.value[n] = the_value_of_the_variable`.

1. Finally, call `input_init(&fc, ...)`


## 2. `input_init(pfc, ...)`

1. Create three arrays with the name of the parameter to be searched for in
   the `file_content` structure, its corresponding associated parameter used
   by CLASS and the computation stage needed.

1. Look for them in `file_content`. If there is none of them is unknown, call
   `input_read_parameters`, if there is one, run a shooting algorithm: 

   1. First evaluate `f = desired - computed`. In the particular case of using
      `Omega_smg` as shooting parameter `f = Omega0_smg_desired -
      Omega0_smg_computed`.

   1. Change guessing param so that `x'= f*x*dxdy`, with `dxdy = dx/dy`.

   1. If `f*f'<0` exit loop.  Else, repeat previous step untill
      it fails more than a certain number of times when it will just
      exit the loop.

   1. Run a bisection method. If the root was not bracketed it will finish the
      hi_class execution with an error.

   and, if more than one unknown parameters are present, try a Newton method
   to find the value of the CLASS associated variables.

1. If shooting worked, call `input_read_parameters`; else, turn on
    `pba->shooting_failed` and wait until `background.c` to exit hi_class to
    play nicely with MontePython.

1. Set `pba->parameters_tuned_smg = _TRUE_;`.


## 3. `input_read_parameters(pfc, ...)`

1. Initialize all paramters with their default values, calling
   `input_default_params` and `input_default_precision`.

1. Overwrite the value of the parameters present in the `file_content`
   structure, `fc`, with their stored value.

