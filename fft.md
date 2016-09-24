FFT (cxxdasp::fft::*)
===============

## How to use

### ex.) Forward FFT using PFFFT library backend

```C++
#include <cxxporthelper/aligned_memory.hpp>
#include <cxxdasp/fft/fft.hpp>
using namespace cxxdasp;

// typedefs
typedef std::complex<float> fft_input_t;
typedef std::complex<float> fft_output_t;

// input & output buffer (requires proper memory alignment)
cxxporthelper::aligned_memory<fft_input_t> in_data(N);
cxxporthelper::aligned_memory<fft_output_t> out_data(N);

fft::fft<fft_input_t, fft_output_t, fft::backend::f::pffft::forward> fftobj;

// setup (window size: N)
fftobj.setup(N, &in_data[0], &out_data[0]);

// perform FFT
fftobj.execute();
```


### ex.) Backward FFT using PFFFT library backend

```C++
#include <cxxporthelper/aligned_memory.hpp>
#include <cxxdasp/fft/fft.hpp>
using namespace cxxdasp;

// typedefs
typedef std::complex<float> fft_input_t;
typedef std::complex<float> fft_output_t;

// input & output buffer (requires proper memory alignment)
cxxporthelper::aligned_memory<fft_input_t> in_data(N);
cxxporthelper::aligned_memory<fft_output_t> out_data(N);

fft::fft<fft_input_t, fft_output_t, fft::backend::f::pffft::backward> fftobj;

// setup (window size: N)
fftobj.setup(N, &in_data[0], &out_data[0]);

// perform FFT
fftobj.execute();

// !!! NOTE !!!
// - Backward FFT result data is scaled with fftobj.scale()
```


### ex.) Real-to-Complex Forward FFT using PFFFT library backend

```C++
#include <cxxporthelper/aligned_memory.hpp>
#include <cxxdasp/fft/fft.hpp>
#include "utils/utils.hpp"
using namespace cxxdasp;

// typedefs
typedef float fft_input_t;
typedef std::complex<float> fft_output_t;

// input & output buffer (requires proper memory alignment)
cxxporthelper::aligned_memory<fft_input_t> in_data(N);
cxxporthelper::aligned_memory<fft_output_t> out_data(utils::forward_fft_real_num_outputs(N));  // size: (N/2) - 1

fft::fft<fft_input_t, fft_output_t, fft::backend::f::pffft::forward_real> fftobj;

// setup (window size: N)
fftobj.setup(N, &in_data[0], &out_data[0]);

// perform FFT
fftobj.execute();
```


### ex.) Complex-to-Real Backward FFT using PFFFT library backend

```C++
#include <cxxporthelper/aligned_memory.hpp>
#include <cxxdasp/fft/fft.hpp>
using namespace cxxdasp;

// typedefs
typedef std::complex<float> fft_input_t;
typedef float fft_output_t;

// input & output buffer (requires proper memory alignment)
cxxporthelper::aligned_memory<fft_input_t> in_data(utils::forward_fft_real_num_outputs(N));  // size: (N/2) - 1
cxxporthelper::aligned_memory<fft_output_t> out_data(N);

fft::fft<fft_input_t, fft_output_t, fft::backend::f::pffft::backward_real> fftobj;

// setup (window size: N)
fftobj.setup(N, &in_data[0], &out_data[0]);

// perform FFT
fftobj.execute();

// !!! NOTE !!!
// - Backward FFT result data is scaled with fftobj.scale()
```

## Supported FFT Backend Libraries

| Library name                | Supported processor        | Supported OS        | Precision        | Performance (x86)     | Performance (AArch32) | License                    | Notes                                                                                       |
|-----------------------------|----------------------------|---------------------|------------------|-----------------------|-----------------------|----------------------------|---------------------------------------------------------------------------------------------|
| PFFFT                       | All processors             | All OS              | Single-precision | Very good             | Good                  | FFTPACK license (BSD-Like) | Most recommended for single-precision FFT. Supports non-power-of-two sized FFT.             |
| FFTS                        | x86, x86_64, ARM (AArch32) | Linux, OSX, Android | Single-precision | Good                  | Very good             | BSD 3-Clause               |                                                                                             |
| Kiss FFT                    | All processors             | All OS              | Single-precision | Normal                | Normal                | BSD 3-Clause               |                                                                                             |
| Ne10                        | ARM (AArch32, AArch64)     | Linux, Android      | Single-precision | -                     | Very good             | BSD 3-Clause               | Fastest on AArch32 and AArch64                                                              |
| muFFT                       | All processors             | All OS              | Single-precision | Good                  | Good                  | MIT                        |                                                                                             |
| Cricket FFT                 | All processors             | All OS              | Single-precision | Good                  | Good                  | zlib license               |                                                                                             |
| FFTW                        | x86, x86_64                | Linux, OSX, Windows | Single & Double  | Very good             | -                     | GPL                        | Supports non-power-of-two sized FFT. Also supports ARM processor, but I haven't tested yet. |
| General Purpose FFT package | All processors             | All OS              | Double-precision | Good                  | Good                  | Original copy-left license | Most recommended for double-precision FFT                                                   |
