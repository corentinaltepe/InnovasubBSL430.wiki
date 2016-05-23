InnovasubBSL430 is a C# library for field firmware update on MSP430 devices via USB. It is NOT a C# wrapper TI's C++ BSL430 library. It is rather written from zero, employing the excellent [HidLibrary](https://github.com/mikeobrien/HidLibrary) by [mikeobrien](https://github.com/mikeobrien).

In order to run a firmware update:
1. Ensure that the flash BSL of the MSP430 is running and that the device is connected to the computer with a USB cable.
2. Run the following code:

`
            // BSL already enumerated
            firmwareUpdater.FirmwareBinary = File.ReadAllText(txBxFirmwareUpdate.Text);

            if (firmwareUpdater.Connected)
            {
                this.Invoke((MethodInvoker)delegate ()
                {
                    firmwareConsole.AddLine("Starting Firmware Update\nDo not disconnect the USB cable. Please wait...");
                });

                firmwareUpdater.startFirmwareUpdate();

                while (firmwareUpdater.Status == FirmwareUpdater.CONNECTED ||
                      firmwareUpdater.Status == FirmwareUpdater.SENDINGDATA)
                {
                    firmwareWorker.ReportProgress((int)(firmwareUpdater.Percentage * 100.0));

                    Thread.Sleep(1000);
                }

                // End of update - Handle errors if any
                if(firmwareUpdater.Status == FirmwareUpdater.COMPLETE)
                {
                    this.Invoke((MethodInvoker)delegate ()
                    {
                        firmwareConsole.AddLine("Operation complete. Nerites firmware was properly updated.");
                    });
                }
                else if (firmwareUpdater.Status == FirmwareUpdater.CANCELED)
                {
                    this.Invoke((MethodInvoker)delegate ()
                    {
                        firmwareConsole.AddLine("Operation canceled. Firmware was not updated. Please try again.");
                    });
                }
                else
                {
                    this.Invoke((MethodInvoker)delegate ()
                    {
                        firmwareConsole.AddLine("Device disconnected. Firmware was not updated. Please verify that the device is properly connected with USB and try again.");
                    });
                }
            }
            else
            {
                this.Invoke((MethodInvoker)delegate ()
                {
                    firmwareConsole.AddLine("Error: Nerites is not detected. Please verify that the device is connected with USB, restart the application and try again.");
                });
            }
`
