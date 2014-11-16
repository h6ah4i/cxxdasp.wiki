Utility scripts
===============

## Makefile

### make doc

Generate API doocuments form source code.

```bash
make doc
```

#### Required softwares
- Doxygen

---

### make codestyle

Apply code formatter.

```bash
make codestyle
```

#### Required softwares
- Artistic Style

---

## utils/

### benchmark_resampler.sh

Launches both benchmark_resampler_quality.sh and benchmark_resampler_speed.sh scripts.

```bash
./utils/benchmark_resampler.sh
# Benchmark result files are stored in the ./benchmark_resampler directory
```

#### Required softwares
- simple-resampler  (example app)
- soxr-resampler  (example app)
- imagemagick
- sox

---

### benchmark_resampler_quality.sh

Compare resampling quality with soxr library.

```bash
./utils/benchmark_resampler_quality.sh
```

#### Required softwares
- simple-resampler  (example app)
- soxr-resampler  (example app)
- sox
- imagemagick

---

### benchmark_resampler_speed.sh

Compare resampling speed with soxr library.

```bash
./utils/benchmark_resampler_speed.sh
```

#### Required softwares
- simple-resampler  (example app)
- soxr-resampler  (example app)
- sox

---

### resample_wav.sh

Wrapper script for simple-resampler/sox-resampler to handle WAV file instead of RAW.

```bash
# Output frequency: 44100 Hz, Quality: 1, using simple-resampler
./utils/resample_wav.sh -f 44100 -b simple-resampler -q1 input.wav output.wav

# Output frequency: 44100 Hz, Quality: 1, using soxr-resampler
./utils/resample_wav.sh -f 44100 -b soxr-resampler -q1 input.wav output.wav
```

#### Required softwares
- simple-resampler  (example app)
- soxr-resampler  (example app)
- sox

---

### gen_smart_resampler_filter_coeffs.sh

Generates FIR coefficient files for smart_resampler class.

```bash
./utils/gen_smart_resampler_filter_coeffs.sh
# generated files are stored in the ./generated_source/ directory.
```

#### Required softwares
- Scilab

---

### sample-format-converter-wav.sh

Convert sampler-format-convert example output RAW files into WAV.

```bash
cd build
./cmake/example/sample-format-converter/sample-format-converter
../utils/sample-format-converter-wav.sh
```

---

### concat_spectrograms.sh

Helper file for the benchmark_resampler_quality.sh script.

---

### find_resampler.sh

Helper file for benchmarking scripts.

---

### gen_spectrograms.sh

Helper file for the benchmark_resampler_quality.sh scripts.

---

### gen_testsounds.sh

Helper file for the benchmark_resampler_quality.sh scripts.

---

### resampling_quality_check.sh

Helper file for the benchmark_resampler_quality.sh scripts.


---

### resampling_speed_check.sh

Helper file for the benchmark_resampler_speed.sh scripts.

---

## android/dep_libs/

### download_dep_libs.sh

```bash
./download_dep_libs.sh
```

#### Required softwares
- CMake
- git

---

## android/utils/

### gen_testsounds.sh, push_testsounds.sh, push_simple-resampler.sh, benchmark_resampler.sh

```bash
cd android
# generate test sound files into the ./android/benchmark_resampler/original_sounds directory
./utils/gen_testsounds.sh
# push test sound files to Android device
./utils/push_testsounds.sh
# push simple-resampler app to Android device
./utils/push_simple-resampler.sh
# run benchmark
./utils/benchmark_resampler.sh
# bechmark result files are stored into the ./android/benchmark_results directory
```

#### Required softwares
- simple-resampler (example app)
- adb
- sox

---

### benchmark_resampler_quality.sh

Helper file for the benchmark_resampler.sh scripts.

---

### resampling_quality_check.sh

Helper file for the benchmark_resampler_quality.sh scripts.
