# How to Configure Tesseract OCR
Most of the configuration files are available under [gold-trust-cost-basis/tessdata/](../tree/main/tessdata).

1. Under your home directory, create a `tessdata` directory.
2. Under your `tessdata` directory, create a `configs` directory.
3. Download the raw [eng.user-patterns-gld](../blob/main/tessdata/eng.user-patterns-gld) file and put it into your `tessdata` directory.
4. Download the raw [eng.user-words-gld](../blob/main/tessdata/eng.user-words-gld) file and put it into your `tessdata` directory.
5. Download the raw [gld](../blob/main/tessdata/configs/gld) file and put it into the `configs` directory.
6. In your `tessdata` directory, either create a symbolic link to the `eng.traineddata` file that is in your *Tesseract OCR* installation or copy the `eng.traineddata` file.

## Command Line Examples

**Linux example:**

```Shell
cd
mkdir -p tessdata/configs
cd tessdata
wget https://github.com/serock/gold-trust-cost-basis/raw/refs/heads/main/tessdata/eng.user-patterns-gld
wget https://github.com/serock/gold-trust-cost-basis/raw/refs/heads/main/tessdata/eng.user-words-gld
ln -s /usr/share/tessdata/eng.traineddata
cd configs
wget https://github.com/serock/gold-trust-cost-basis/raw/refs/heads/main/tessdata/configs/gld

```

**Windows Command Prompt example:**

```Batchfile
cd %USERPROFILE%
md tessdata\configs
cd tessdata
curl -L -o eng.user-patterns-gld ^
  https://github.com/serock/gold-trust-cost-basis/raw/refs/heads/main/tessdata/eng.user-patterns-gld
curl -L -o eng.user-words-gld ^
  https://github.com/serock/gold-trust-cost-basis/raw/refs/heads/main/tessdata/eng.user-words-gld
copy %LOCALAPPDATA%\Programs\Tesseract-OCR\tessdata\eng.traineddata
cd configs
curl -L -o gld ^
  https://github.com/serock/gold-trust-cost-basis/raw/refs/heads/main/tessdata/configs/gld
```