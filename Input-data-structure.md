Before we start training/evaluating/implementing new architectures, we need to prepare directories containing input data (in h5 format).

For the background samples, directories should follow the following convention:

```bash
some_background_path/base_X/sample_1.h5
some_background_path/base_X/sample_2.h5
some_background_path/base_X/sample_3.h5
...
```

where "base_X" should specify the EFP base used to produce the samples, e.g. "base_4". If you don't case about the EFP variables or you don't include them in the input data, you should still follow the same convention. In such case, you can use any number, e.g. "base_0".

Similarly for the signal, we should put samples in directories specifying EFP base, but this time we also need to prepare sub-directories for different signal points:


```bash
some_signal_path/1500GeV_0.15/base_X/sample_1.h5
some_signal_path/1500GeV_0.15/base_X/sample_2.h5
some_signal_path/1500GeV_0.30/base_X/sample.h5
some_signal_path/1500GeV_0.45/base_X/sample.h5
some_signal_path/1500GeV_0.60/base_X/sample.h5
some_signal_path/1500GeV_0.75/base_X/sample.h5
some_signal_path/2000GeV_0.15/base_X/sample.h5
...
```

so files for each sample should be stored in a separate directory, which contains mass and r_inv of the sample, then inside of this directory there is another one specifying EFP base. The naming of the signal directories should be exactly as in the example above.

**TODO: this is quite stupid - we should think of a better way to do that.**

