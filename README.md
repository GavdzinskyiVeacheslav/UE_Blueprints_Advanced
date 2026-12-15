# Blueprints Advanced

A third-person interaction demo built in Unreal Engine 5.9. The same input operates a door, a lamp, an ATM and a three-reel slot machine. The character starts with $100 in game currency.

![The character beside the slot machine and ATM](Docs/02-SlotMachine.png)

## Try it

Open **BluePrints_3.uproject** in Unreal Engine 5.9 and press **Alt + P** to play ThirdPersonMap. Use **WASD** to move, the mouse to look around and **E** to interact.

1. Check your balance at the ATM.
2. Spend $50 on a spin, then return to the ATM to see the updated balance.
3. Toggle the lamp and open the door. Compare the two door Blueprints in the editor.

## How it works

- **BP_DoorCasting** checks the overlapping character with a cast and enables input locally.
- **BP_DoorInterface** receives an interaction through **BPI_Interact**. A Timeline drives the door rotation.
- **BP_Lamp**, **BP_ATM** and **BP_SlotMachine** implement that same interface. Each object handles the event differently.
- **BPI_Character** exposes the balance to other Blueprints. The ATM reads it and the machine updates it when a spin starts.

Explore these assets under **Content/Blueprints** and the player graph under **Content/ThirdPerson/Blueprints**.

![Slot machine interaction graph](Docs/BP_SlotMachine-EventGraph.png)

[Original video tutorial](https://youtu.be/f-OFKpujoTc?list=PLncmXJdh4q8-MxW1xUe_VYSArsyn4AgkA)
