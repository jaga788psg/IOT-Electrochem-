# IOT-Electrochem
An Android application that simulates a portable IoT electrochemical sensor for nitrite monitoring using green-synthesized carbon-rich CuO nanoparticles. The app replicates the functionality of commercial electrochemical workstations with a user-friendly interface for Cyclic Voltammetry (CV), Square Wave Voltammetry (SWV), and Differential Pulse Voltammetry (DPV). It includes Bluetooth connectivity to pair with external sensor hardware, real-time graph plotting, and cloud simulation features.

This project accompanies the research paper:
"Green-Synthesized Carbon-Rich CuO Nanoparticles Integrated with an IoT Platform for Smart Nitrite Monitoring in Complex Food and Water Samples"

📱 Features
Three Electrochemical Modes – CV, SWV, and DPV with editable parameters (potential range, amplitude, frequency, etc.)

Live Graph – Real-time voltammogram plotting using MPAndroidChart

Bluetooth Integration – Scan, pair, and connect to Bluetooth devices (simulated data transfer)

Results Display – Peak current, peak potential, and estimated nitrite concentration

IoT Simulation – Save data locally or "upload to cloud" (demo action)

Modern Material Design – Clean, intuitive interface inspired by commercial potentiostats


🛠 Prerequisites
Android Studio Flamingo (2022.2.1) or newer

Android SDK API level 24+ (Android 7.0)

A physical Android device with Bluetooth (or emulator with Bluetooth support – limited)

Basic knowledge of Android development (for modifications)

🚀 Installation
Clone the repository

bash
git clone https://github.com/jaga788psg/IOT-Electrochem.git
Open in Android Studio

Select "Open an existing project" and navigate to the cloned folder.

Sync Gradle

Wait for dependencies to download (MPAndroidChart, Kotlin coroutines, etc.)

Run the app

Connect your Android device via USB (enable Developer Options and USB Debugging)

Or use an emulator (Bluetooth may not work on emulator)

Click Run (green triangle) in Android Studio.

📖 Usage
Launch the app – You'll see the main screen with tabs for CV, SWV, DPV.

Connect to Bluetooth

Tap Connect (top right).

Select a paired Bluetooth device from the list (or pair first in system settings).

Connection status will update.

Select a technique – Tap CV, SWV, or DPV tab.

The corresponding parameter panel appears. Edit values as needed.

Run an experiment

Tap Start CV (or Start SWV/DPV).

A simulated voltammogram appears on the graph, and result values update.

Tap Stop to clear.

Save/Upload

Tap Save to simulate local storage.

Tap Cloud to simulate cloud upload.

Note: The app currently uses simulated data. To integrate real sensor readings, modify BluetoothManager.kt to parse incoming bytes and update the graph accordingly.

🔧 Bluetooth Setup (Real Hardware)
If you have a custom Bluetooth Low Energy (BLE) or SPP sensor:

Ensure your sensor is paired with the Android device (via system settings).

The app uses the standard SPP UUID (00001101-0000-1000-8000-00805F9B34FB). Modify BluetoothManager.kt if your device uses a custom UUID.

Once connected, you can read/write data using bluetoothSocket?.inputStream and outputStream.

For BLE devices, you'll need to replace BluetoothManager with a BLE implementation (using BluetoothLeScanner and BluetoothGatt).

📁 Project Structure
text
GreenCuO-Sensor-Android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/greencuosensor/
│   │   │   │   ├── MainActivity.kt          # UI and logic
│   │   │   │   ├── BluetoothManager.kt      # Bluetooth connection helper
│   │   │   │   └── (other helpers if any)
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   └── activity_main.xml    # Main layout
│   │   │   │   ├── drawable/                # Button shapes, icons
│   │   │   │   ├── values/
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   └── styles.xml
│   │   │   └── AndroidManifest.xml
│   │   └── build.gradle
│   └── ...
├── README.md
└── .gitignore
🧰 Technologies Used
Kotlin – Primary language

Android Jetpack – AppCompat, Material Design, Lifecycle

MPAndroidChart – Graph plotting

Kotlin Coroutines – Background tasks for Bluetooth

Bluetooth Classic (SPP) – Device communication

🤝 Contributing
Contributions are welcome! Please open an issue or pull request for any improvements or bug fixes. If you adapt this for a real sensor, consider sharing your changes.

📄 License
This project is licensed under the MIT License – see the LICENSE file for details.

📬 Contact
For questions regarding the research paper or sensor hardware, please refer to the original authors. For app-related issues, feel free to open a GitHub issue.

