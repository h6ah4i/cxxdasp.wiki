IIR Filter (cxxdasp::filter::*)
===============

## How to use

### ex.) Biquad filter (Direct Form 1)

```C++
#include <cxxdasp/filter/biquad/biquad_filter.hpp>
#include <cxxdasp/filter/biquad/biquad_filter_core_operators.hpp>

// typedefs
typedef datatype::f32_stereo_frame_t frame_t;
typedef filter::general_biquad_direct_form_1_core_operator<frame_t> core_operator_t;

// input & output data buffer
frame_t src_data[N] = ...;
frame_t dest_data[N];

// filter parameter
filter::filter_params_t f_params;

f_params.type = filter::types::LowPass;
f_params.fs = 44100.0;
f_params.f0 = 1000.0;
f_params.db_gain = 6.0; // no-effect for the low pass filter
f_params.q = 0.7071;

// setup filter
filter::biquad_filter<frame_t, core_operator_t> flt;
flt.init(f_params);

// perform fitering
flt.perform(src_data, dest_data, N);
```


### ex.) Biquad filter (Direct Form 1, NEON optimized version)

```C++
// Modify the line 6 of the above example as the following:
typedef filter::f32_stereo_neon_biquad_direct_form_1_core_operator core_operator_t;
```

---

### ex.) Biquad filter (Transposed Direct Form 2)

```C++
#include <cxxdasp/filter/biquad/biquad_filter.hpp>
#include <cxxdasp/filter/biquad/biquad_filter_core_operators.hpp>

// typedefs
typedef datatype::f32_stereo_frame_t frame_t;
typedef filter::general_biquad_transposed_direct_form_2_core_operator<frame_t> core_operator_t;

// input & output data buffer
frame_t src_data[N] = ...;
frame_t dest_data[N];

// filter parameter
filter::filter_params_t f_params;

f_params.type = filter::types::LowPass;
f_params.fs = 44100.0;
f_params.f0 = 1000.0;
f_params.db_gain = 6.0; // no-effect for the low pass filter
f_params.q = 0.7071;

// setup filter
filter::biquad_filter<frame_t, core_operator_t> flt;
flt.init(f_params);

// perform fitering
flt.perform(src_data, dest_data, N);
```


### ex.) Biquad filter (Transposed Direct Form 2, NEON optimized version)

```C++
// Modify the line 6 of the above example as the following:
typedef filter::f32_stereo_neon_biquad_transposed_direct_form_2_core_operator core_operator_t;
```

---

### ex.) Linear integrated trapezoidal state variable filter

```C++
#include <cxxdasp/filter/tsvf/tsvf.hpp>
#include <cxxdasp/filter/tsvf/tsvf_core_operators.hpp>

// typedefs
typedef datatype::f32_stereo_frame_t frame_t;
typedef filter::general_tsvf_core_operator<frame_t> core_operator_t;

// input & output data buffer
frame_t src_data[N] = ...;
frame_t dest_data[N];

// filter parameter
filter::filter_params_t f_params;

f_params.type = filter::types::LowPass;
f_params.fs = 44100.0;
f_params.f0 = 1000.0;
f_params.db_gain = 6.0; // no-effect for the low pass filter
f_params.q = 0.7071;

// setup filter
filter::trapezoidal_state_variable_filter<frame_t, core_operator_t> flt;
flt.init(f_params);

// perform fitering
flt.perform(src_data, dest_data, N);
```

### ex.) Linear integrated trapezoidal state variable filter (NEON optimized version)

```C++
// Modify the line 6 of the above example as the following:
typedef filter::f32_stereo_neon_tsvf_core_operator core_operator_t;
```


## Performance

### on x86_64 Linux

- CPU: i7-3612QM CPU @ 2.10GHz
- OS: Ubuntu 14.04 (64 bit)
- Compiler: g++ (Ubuntu 4.8.2-19ubuntu1) 4.8.2
- Optimization: -O3 -msse -msse2 -msse3

| Performance | For monaural data                                           | Speed | For stereo data                                                | Speed |
|-------------|-------------------------------------------------------------|-------|----------------------------------------------------------------|-------|
| Best        | general_biquad_direct_form_1_core_operator                  | 1.0   | general_biquad_direct_form_1_core_operator                     | 1.0   |
|             | general_biquad_transposed_direct_form_2_core_operator       | 0.82  | general_biquad_transposed_direct_form_2_core_operator          | 0.89  |
| Worst       | general_tsvf_core_operator                                  | 0.58  | general_tsvf_core_operator                                     | 0.53  |


### on AArch32 Linux (Nexus 5)

- CPU: Krait 400 2.26 GHz
- OS: Android 4.4.4, Linux 3.4.0
- Compiler: arm-linux-androideabi-g++ (GCC) 4.9 20140514 (android-ndk32-r10b)
- Optimization: Release with -O3
- Target ABI: armeabi-v7a-hard

| Performance | For monaural data                                           | Speed | For stereo data                                               | Speed |
|-------------|-------------------------------------------------------------|-------|---------------------------------------------------------------|-------|
| Best        | general_biquad_direct_form_1_core_operator                  | 1.0   | f32_stereo_neon_biquad_transposed_direct_form_2_core_operator | 1.0   |
|             | f32_mono_neon_tsvf_core_operator                            | 0.7   | f32_stereo_neon_biquad_direct_form_1_core_operator            | 0.86  |
|             | f32_mono_neon_biquad_transposed_direct_form_2_core_operator | 0.71  | general_biquad_transposed_direct_form_2_core_operator         | 0.80  |
|             | general_biquad_transposed_direct_form_2_core_operator       | 0.63  | general_biquad_direct_form_1_core_operator                    | 0.80  |
|             | f32_mono_neon_biquad_direct_form_1_core_operator            | 0.51  | f32_stereo_neon_tsvf_core_operator                            | 0.77  |
| Worst       | general_tsvf_core_operator                                  | 0.35  | general_tsvf_core_operator                                    | 0.37  |


### on AArch64 Linux (Nexus 9)

- CPU: Tegra K1 Denver 2.3 GHz
- OS: Android 5.0, Linux 3.10.40
- Compiler: arm-linux-androideabi-g++ (GCC) 4.9 20140827 (android-ndk-r10c)
- Optimization: Release with -O3
- Target ABI: arm64-v8a

| Performance | For monaural data                                           | Speed | For stereo data                                               | Speed |
|-------------|-------------------------------------------------------------|-------|---------------------------------------------------------------|-------|
| Best        | general_biquad_direct_form_1_core_operator                  | 1.0   | f32_stereo_neon_biquad_direct_form_1_core_operator            | 1.0   |
|             | f32_mono_neon_biquad_transposed_direct_form_2_core_operator | 0.92  | f32_stereo_neon_biquad_transposed_direct_form_2_core_operator | 0.66  |
|             | general_biquad_transposed_direct_form_2_core_operator       | 0.75  | general_biquad_transposed_direct_form_2_core_operator         | 0.54  |
|             | general_tsvf_core_operator                                  | 0.65  | general_biquad_direct_form_1_core_operator                    | 0.51  |
|             | f32_mono_neon_tsvf_core_operator                            | 0.63  | f32_stereo_neon_tsvf_core_operator                            | 0.49  |
| Worst       | f32_mono_neon_biquad_direct_form_1_core_operator            | 0.61  | general_tsvf_core_operator                                    | 0.37  |
