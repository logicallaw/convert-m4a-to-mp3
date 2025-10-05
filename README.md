# M4A to MP3 Converter (Conda/Pydub)

This project converts M4A audio files to MP3 audio using Python.

This simple program batch-converts .m4a audio files into .mp3 format using Python’s **Pydub** library and **FFmpeg**.
It is designed to run inside a Conda virtual environment.

## Prerequisites

Before using this script, make sure **Conda** or **Miniconda** is installed on your system.
When setting up the Conda environment, **FFmpeg** will be automatically installed.

## 🚀 How to Use

Use the provided environment.yml file to create a Conda virtual environment.

1. Create a Conda virtual environment:
   ```bash
   conda env create -f environment.yml
   ```

2. Activate the virtual environment:
   ```bash
   conda activate convert-env
   ```

3. Place your M4A files inside the `inputs` folder.
   ```bash
   mkdir inputs
   ```

4. Run the script, and the converted MP3 files will be saved in the `outputs` folder.
   ```bash
   python main.py
   ```

## 📄 Licesne
This project is licensed under the MIT License. For more details, please refer to the [LICENSE](LICENSE) file.