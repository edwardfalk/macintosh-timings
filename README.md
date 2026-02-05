# Macintosh CRT Timings for Raspberry Pi (KMS)

This repository contains configuration files for driving a classic Macintosh CRT (e.g., from a Mac SE/Classic) using a Raspberry Pi 5 with the modern VC4 KMS driver.

## Files

*   **`classic-crt-dpi-overlay.dts`**: The Device Tree Overlay source file defining the specific panel timings (512x342 @ ~60Hz) and pin configurations for the DPI interface.
*   **`config.txt`**: A reference configuration file (from `/boot/firmware/config.txt`) showing how the overlay is loaded and other necessary system settings.

## Usage

1.  **Compile the Overlay**:
    You need to compile the `.dts` source into a binary `.dtbo` file using the Device Tree Compiler (`dtc`).

    ```bash
    dtc -I dts -O dtb -o classic-crt-dpi.dtbo classic-crt-dpi-overlay.dts
    ```

2.  **Install the Overlay**:
    Copy the compiled `.dtbo` file to your firmware overlays directory.

    ```bash
    sudo cp classic-crt-dpi.dtbo /boot/firmware/overlays/
    ```

3.  **Configure `config.txt`**:
    Add the following lines to your `/boot/firmware/config.txt` (see the included `config.txt` for a full example):

    ```ini
    # Disable firmware KMS setup to allow our overlay to handle it
    disable_fw_kms_setup=1
    
    # Load the VC4 KMS driver
    dtoverlay=vc4-kms-v3d
    
    # Load our custom CRT overlay
    dtoverlay=classic-crt-dpi
    
    # Optional: Stabilize the DPI pixel clock
    force_turbo=1
    core_freq_min=500
    ```

4.  **Reboot**:
    Restart your Raspberry Pi to apply the changes.
