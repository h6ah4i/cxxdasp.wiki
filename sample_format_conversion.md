Sample format conversion (cxxdasp::converter::*)
===============

## How to use

### ex.) S16 Stereo -> F32 Stereo conversion

```C++
#include <cxxdasp/converter/sample_format_converter.hpp>
#include <cxxdasp/converter/sample_format_converter_core_operators.hpp>
using namespace cxxdasp;

// typedefs
typedef datatype::audio_frame<int16_t, 2> src_frame_t;
typedef datatype::audio_frame<float, 2> dest_frame_t;
typedef converter::general_sample_format_converter_core_operator<src_frame_t, dest_frame_t> core_operator_t;
typedef converter::sample_format_converter<src_frame_t, dest_frame_t, core_operator_t> stereo_f32_to_s16_converter_t;

// input & output data buffer
src_frame_t src_data[N] = ...;
dest_frame_t dest_data[N];

// perform conversion
stereo_f32_to_s16_converter_t conv;
conv.convert(src_data, dest_data, N);
```

### ex.) S16 Stereo -> F32 Stereo conversion (SSE optimized version)

```C++
#include <cxxdasp/converter/sample_format_converter.hpp>
#include <cxxdasp/converter/sample_format_converter_core_operators.hpp>
using namespace cxxdasp;

// typedefs
typedef datatype::audio_frame<int16_t, 2> src_frame_t;
typedef datatype::audio_frame<float, 2> dest_frame_t;
typedef converter::s16_to_f32_stereo_sse_sample_format_converter_core_operator core_operator_t;
typedef converter::sample_format_converter<src_frame_t, dest_frame_t, core_operator_t> stereo_f32_to_s16_converter_t;

// input & output data buffer
src_frame_t src_data[N] = ...;
dest_frame_t dest_data[N];

// perform conversion
stereo_f32_to_s16_converter_t conv;
conv.convert(src_data, dest_data, N);
```


## List of optimized version of core_operator classes

### SSE (x86, x86_64)

- f32_to_s16_mono_sse_sample_format_converter_core_operator
- f32_to_s16_stereo_sse_sample_format_converter_core_operator
- s16_mono_to_f32_stereo_sse_sample_format_converter_core_operator
- s16_to_f32_mono_sse_sample_format_converter_core_operator
- s16_to_f32_stereo_sse_sample_format_converter_core_operator

### NEON (AArch32, AArch64)

- s16_to_f32_mono_neon_sample_format_converter_core_operator
- s16_to_f32_stereo_neon_sample_format_converter_core_operator
- s16_mono_to_f32_stereo_neon_sample_format_converter_core_operator
- f32_to_s16_mono_neon_sample_format_converter_core_operator
- f32_to_s16_stereo_neon_sample_format_converter_core_operator


- s16_mono_to_f32_stereo_neon_fast_sample_format_converter_core_operator
- s16_to_f32_stereo_neon_fast_sample_format_converter_core_operator
- s16_to_f32_mono_neon_fast_sample_format_converter_core_operator
- f32_to_s16_mono_neon_fast_sample_format_converter_core_operator
- f32_to_s16_stereo_neon_fast_sample_format_converter_core_operator

#### NOTE

These "fast" versions use a bit different scaling factor compared to the normal ones.

|                  | Scaling factor |
|------------------|----------------|
| **Normal**       |  2^(n-1) - 1   |
| **Fast version** |  2^(n-1)       |

(n: bit depth of the destination format)
