Cascaded IIR Filter (cxxdasp::filter::*)
===============

## How to use

### ex.) Cascaded Biquad filter (Transposed Direct Form 2, cascade 2 filters)

```C++
#include <cxxdasp/filter/biquad/biquad_filter_core_operators.hpp>
#include <cxxdasp/filter/cascaded_biquad/cascaded_biquad_filter.hpp>
#include <cxxdasp/filter/cascaded_biquad/cascaded_biquad_filter_core_operators.hpp>

// typedefs
typedef datatype::f32_stereo_frame_t frame_t;
typedef filter::general_biquad_transposed_direct_form_2_core_operator<frame_t> single_filter_core_operator_t;
typedef filter::general_cascaded_biquad_core_operator<single_filter_core_operator_t, 2> cascaded_filter_core_operator_t;

// input & output data buffer
frame_t src_data[N] = ...;
frame_t dest_data[N];

// filter parameters
filter::filter_params_t f_params[2];

f_params[0].type = filter::types::LowPass;
f_params[0].fs = 44100.0;
f_params[0].f0 = 1000.0;
f_params[0].db_gain = 6.0; // no-effect for the low pass filter
f_params[0].q = 0.7071;

f_params[1].type = filter::types::LowPass;
f_params[1].fs = 44100.0;
f_params[1].f0 = 1000.0;
f_params[1].db_gain = 6.0; // no-effect for the low pass filter
f_params[1].q = 0.7071;

// setup filter
filter::cascaded_biquad_filter<frame_t, cascaded_fillter_core_operator_t> flt;
flt.init_all(f_params);

// perform fitering
flt.perform(src_data, dest_data, N);
```

### ex.) Biquad filter (Transposed Direct Form 2, cascade 2 filters, NEON optimized version)

```C++
// Modify the line 7 of the above example as the following:
typedef filter::f32_stereo_neon_cascaded_2_biquad_transposed_direct_form_2_core_operator cascaded_filter_core_operator_t;

```

---

### ex.) Linear integrated trapezoidal state variable filter (cascade 2 filters)

```C++
#include <cxxdasp/filter/tsvf/tsvf_core_operators.hpp>
#include <cxxdasp/filter/cascaded_tsvf/cascaded_tsvf.hpp>
#include <cxxdasp/filter/cascaded_tsvf/cascaded_tsvf_core_operators.hpp>

// typedefs
typedef datatype::f32_stereo_frame_t frame_t;
typedef filter::general_tsvf_core_operator<frame_t> single_filter_core_operator_t;
typedef filter::general_cascaded_tsvf_core_operator<single_filter_core_operator_t, 2> cascaded_filter_core_operator_t;

// input & output data buffer
frame_t src_data[N] = ...;
frame_t dest_data[N];

// filter parameters
filter::filter_params_t f_params[2];

f_params[0].type = filter::types::LowPass;
f_params[0].fs = 44100.0;
f_params[0].f0 = 1000.0;
f_params[0].db_gain = 6.0; // no-effect for the low pass filter
f_params[0].q = 0.7071;

f_params[1].type = filter::types::LowPass;
f_params[1].fs = 44100.0;
f_params[1].f0 = 1000.0;
f_params[1].db_gain = 6.0; // no-effect for the low pass filter
f_params[1].q = 0.7071;

// setup filter
filter::cascaded_trapezoidal_state_variable_filter<frame_t, cascaded_filter_core_operator_t> flt;
flt.init_all(f_params);

// perform fitering
flt.perform(src_data, dest_data, N);
```


## Performance

### X86_64

No special optimized is available for now...

### on Linux AArch32 (Nexus 5)

- CPU: Krait 400 2.26 GHz
- OS: Android 4.4.4, Linux 3.4.0
- Compiler: arm-linux-androideabi-g++ (GCC) 4.9 20140827 (android-ndk-r10c)
- Optimization: Release with -O3
- Target ABI: armeabi-v7a-hard

| Performance | For stereo data                                                                                                                  | Speed |
|-------------|----------------------------------------------------------------------------------------------------------------------------------|-------|
| Best        | f32_stereo_neon_cascaded_2_biquad_transposed_direct_form_2_core_operator                                                         | 1.0   |
|             | general_cascaded_biquad_core_operator&lt;f32_stereo_neon_biquad_transposed_direct_form_2_core_operator, 2&gt;                    | 0.68  |
| Worst       | general_cascaded_biquad_core_operator&lt;general_biquad_transposed_direct_form_2_core_operator&lt;f32_stereo_frame_t&gt;, 2&gt;  | 0.82  |


### on Linux AArch64 (Nexus 9)

- CPU: Tegra K1 Denver 2.3 GHz
- OS: Android 5.0, Linux 3.10.40
- Compiler: arm-linux-androideabi-g++ (GCC) 4.9 20140827 (android-ndk-r10c)
- Optimization: Release with -O3
- Target ABI: arm64-v8a


| Performance | For stereo data                                                                                                                  | Speed |
|-------------|----------------------------------------------------------------------------------------------------------------------------------|-------|
| Best        | f32_stereo_neon_cascaded_2_biquad_transposed_direct_form_2_core_operator                                                         | 1.0   |
|             | general_cascaded_biquad_core_operator&lt;f32_stereo_neon_biquad_transposed_direct_form_2_core_operator, 2&gt;                    | 0.56  |
| Worst       | general_cascaded_biquad_core_operator&lt;general_biquad_transposed_direct_form_2_core_operator&lt;f32_stereo_frame_t&gt;, 2&gt;  | 0.46  |

