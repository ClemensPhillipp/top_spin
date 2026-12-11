# Top Spin

Sequences a stepper motor and a platform servo through turns, reversals and boarding-platform motion.

[Top Spin on mini-fair](https://mini-fair.com/en/model/top-spin/)

[Building instructions](https://mini-fair.com/wp-content/uploads/2025/10/Anleitung_top_spin.pdf) · [Wiring diagram](https://mini-fair.com/wp-content/uploads/2025/10/wiring_top_spin.pdf) · [STL files on Cults3D](https://cults3d.com/en/3d-model/game/3d-printable-top-spin-ride-model-h0)

## Build and upload

1. Copy [`Top_Spin.ino`](Top_Spin.ino) into a folder named `Top_Spin` and open it in the Arduino IDE.
2. In Boards Manager, install the package for the board specified in the wiring diagram. Select your board and serial port under **Tools**.
3. Install **Stepper** and **Servo** from Library Manager. Click **Verify** and then **Upload**. Leave the motor supply disconnected during upload.

## Pin assignments

These are the pin numbers used by the sketch. Use the model documentation for the power supply and complete wiring.

| Arduino pin | Connection |
| --- | --- |
| D2, D4, D3, D5 | Stepper constructor order |
| D6 | Platform servo |

## Configuration

Set `highest_pos` and `lowest_pos` for platform clearance. The sketch uses 2,048 steps per revolution for its quarter-turn and half-turn moves.

## License

The original mini-fair firmware and repository documentation are covered by the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_LICENSES.md) for the Arduino platform and libraries. Downloadable model files follow the terms on their own listing.
