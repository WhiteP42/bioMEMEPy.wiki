## bioMEMEPy manual and use instructiuons

bioMEMEPy is a scripting tool and, therefore, has no CLI. bioMEMEPy has to be used by calling the available functions
via the API and never trying to call individual tool functions or parts of the default pipeline. Check below to see
how to install, call and customize your motif discovery run.

> Remember that bioMEMEPy is still in early alpha: bugs are expected, interface may be acward or choppy. Please for any
> comments or issues, use the issues tab on GitHub to log them so they can be solved swiftly.

### Installation

You can istall bioMEMEPy by running the following on the terminal:

>```pip install git+https://github.com/WhiteP42/bioMEMEPy.git```

bioMEMEPy has no dependencies and, therefore, it should be the only package that gets installed.

### Available commands and calls

bioMEMEPy gives you access to the following via its API:

`bioMEMEPy.meme()`: The main function of the package, it's what calls the motif discovery pipeline and where all the
arguments will be placed, which are descrived in the next section.

`bioMEMEPy.mnm.X`: This is an optional library with all DNA, RNA and protein alphabets. You can use it to fill the
`alphabet` argument since it's a mandatory argument.

### Mandatory arguments

bioMEMEPy requires a minimum of 4 arguments to function correctly, which are the following and must be filled in the
following order, with the following variable types:

`fasta | 'str'`: This argument is used to declare the path to your fasta file.

`alphabet | 'list'`: This is a list of the alphabet your fasta is using (DNA, RNA or protein). You can use
`bioMEMEPy.mnm.X` for it.

`model | 'str'`: Name of the model you wish to call, according to your needs. Currently only OOPS is supported. Use
lowercase.

`m_length | 'int'`: Length of the motif you wish to look for. Currently, dinamic length is not supported, although
planned.

### Optional arguments and run customization:

Besides the previous arguments, bioMEMEPy offers a plethora of optional arguments for better control. They are the
following, with its default value attached:

`top_val = 0.5`:

`seed_limit = 5000`: Maximum amount of seeding k-mers that will be considered for EM evaluation.

`threshold = 1e-5`: Convergence threshold for the EM algorithm. The lower it is, the lesser the values inside the PWM
must change for the algorithm to consider convergence of the iterations.

`max_iter = 200`: Maximum number of iterations the EM will perform before finalizing the result.

`emp_background = False`:

`lazy = True`: Optimization for seed selection. When on, only an E-step will be performed on seeding k-mers, and then
only the top 50 seeding candidates will go through the remaining M-step E-step. This is done to avoid local maxima as
much as possible while also speeding up the seeding process since the M-step is the heaviest computationally-wise.