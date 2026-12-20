# Sorting Boxes based in Height

I programmed this box-sorting project in **Siemens TIA Portal V16** and simulated it in **Factory I/O**. The project sorts boxes by height and uses stops as part of the sorting sequence.

**PLC:** Siemens SIMATIC S7-300, **CPU 313C-2 DP** (`6ES7313-6CG04-0AB0`).

## Factory I/O demo

The video shows palletized boxes moving along the infeed conveyor to the sorting junction. The line uses stops to control the flow of boxes before routing them by height:

- **Small (S)** boxes go to the **left** conveyor.
- **Medium (M)** and **large (L)** boxes go to the **right** conveyor.

[Download the Factory I/O demo video (MP4)](https://github.com/Abobaker11/Sorting-Boxes-based-in-Height/releases/download/factory-io-demo/Sorting_Boxes_by_Height_Factory_IO_Demo.mp4)

## Ladder logic

[View the ladder logic (PDF)](Ladder%20Logic.pdf). This four-page TIA Portal export shows all 16 networks in `Main [OB1]`, including start/stop controls, pallet loading, height detection, and the left and right conveyor sequences.

## How to open the project

1. Download [Sorting_Boxes_based_in_Height_TIA_V16.zip](https://github.com/Abobaker11/Sorting-Boxes-based-in-Height/raw/main/Sorting_Boxes_based_in_Height_TIA_V16.zip).
2. Extract the entire ZIP.
3. Open `Sorted-byHeight with stops.ap16` from the extracted folder in Siemens TIA Portal V16. Keep the rest of the project folder alongside it.
