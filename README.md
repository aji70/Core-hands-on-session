# 💊 Medication Reminder Smart Contract

## Overview  
The **MedicationReminder** contract is a simple on-chain reminder system that helps users manage their medications by storing dosage details, frequency, and timestamps of when the medication was last taken.  

It is paired with a **MedicationReminderFactory** contract that allows users to **create their own MedicationReminder instances**, ensuring each user has a personal reminder contract while keeping deployments scalable.  

This project is a great demonstration of **structs, mappings, events, and factory design patterns in Solidity**.  

---

## ✨ Features  

### MedicationReminder
- **Add Medication** – Register a new medication with its name, dosage, and frequency (in seconds).  
- **Take Medication** – Records when a user takes a medication, enforcing the required interval (`frequency`) between doses.  
- **Track Medications** – Each medication stores:
  - `id`
  - `name`
  - `dosage`
  - `frequency`
  - `lastTakenAt` (timestamp)  
- **Get Medication Info** – Fetch details of a specific medication.  
- **Events** – Emits `MedicationAdded` and `MedicationTaken` for activity tracking.  

### MedicationReminderFactory
- **Create Personal Contracts** – Users can deploy their own `MedicationReminder` instance.  
- **Track User Contracts** – Keeps record of all `MedicationReminder` contracts deployed by each user.  
- **Events** – Emits `MedicationReminderCreated` whenever a new contract is deployed.  

---

## 🔧 Contract Details  

- **Solidity Version:** `^0.8.24`  
- **License:** MIT  
- **Core Storage:**  
  - `Medication` struct  
  - `mapping(uint => Medication) medications`  
  - `uint medicationsCount`  
  - `mapping(address => address[]) userContracts` (in Factory)  

---

## 📜 Functions  

### MedicationReminder
- `addMedication(string _name, uint _dosage, uint _frequency)`  
  Adds a new medication with its dosage and frequency.  

- `takeMedication(uint _id)`  
  Marks a medication as taken, validating that enough time has passed since the last dose.  

- `getMedication(uint _id) → (string, uint, uint, uint)`  
  Returns medication details (name, dosage, frequency, lastTakenAt).  

### MedicationReminderFactory
- `createMedicationReminder()`  
  Deploys a new `MedicationReminder` contract and assigns it to the caller.  

- `getUserContracts() → address[]`  
  Returns the list of reminder contracts owned by the caller.  

---

## 🚀 Contract
0x4e1f3fD9F75BC6d5A4a0e1A0aeCFDB5fbdB7D5F0