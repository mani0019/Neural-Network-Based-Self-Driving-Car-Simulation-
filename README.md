# 🏎️ AI Self-Driving Car Simulation

A high-performance, browser-based autonomous driving simulation built from the ground up using **Vanilla JavaScript**. This project demonstrates how a vehicle can learn to navigate complex environments and avoid obstacles using a custom-built Neural Network, without the help of any external machine learning libraries.

---

### ✨ Key Features
* 🧠 **Neural Network from Scratch:** Built the entire ML architecture (layers, neurons, weights) using pure JS logic.
* 🛰️ **Ray-Casting Sensors:** Implemented a custom sensor system using distance rays to detect road boundaries and obstacles in real-time.
* 📈 **Real-Time Visualization:** Live dashboard showing sensor readings, neural network activations, and weight adjustments.
* 🧬 **Evolutionary Training:** Trained the model through repeated simulations, where the "best" car's brain is saved and mutated to improve path selection.
* ⚡ **Zero Dependencies:** No TensorFlow or external libraries—just pure mathematics (Linear Algebra & Trigonometry) and HTML5 Canvas.

---

### 🛠️ Tech Stack
* **Language:** JavaScript (ES6+)
* **Graphics:** HTML5 Canvas API
* **Logic:** Neural Network & Physics-based movement

---

### 📂 Project Structure & Setup

```bash
# Project Folder Structure
# ├── index.html        # Main simulation entry point
# ├── style.css         # UI and Layout
# ├── car.js            # Car physics and sensor logic
# ├── network.js        # Neural network architecture
# ├── sensor.js         # Ray-casting implementation
# └── visuals/          # Project screenshots and GIFs

# 1. Clone the repository
git clone [https://github.com/mani0019/self-driving-car-sim.git](https://github.com/mani0019/self-driving-car-sim.git)

# 2. Enter the project directory
cd self-driving-car-sim

# 3. Launch the project
# No installation required! Just open index.html in your browser.
open index.html
🧠 How It Works
Perception (Sensors): The car uses "distance rays" to perceive its surroundings. These rays calculate the distance between the car and the road borders or other vehicles.

The Brain (Neural Network): The sensor data is fed into a Feedforward Neural Network. The network processes these inputs through hidden layers to decide the car's next move (Left, Right, Accelerate, or Brake).

The Learning Process: Through a process of Mutation, we take the brain of the most successful car (the one that drove the furthest) and apply small random changes to its weights. Over several generations, the car learns to navigate perfectly.

🚀 Future Improvements
🛣️ Dynamic Traffic: Implement more complex traffic patterns to test the car's agility.

🛤️ Custom Tracks: Allow users to draw their own road boundaries for the car to learn.

💾 Global Leaderboard: Save the best "Brains" to a database for others to test.

👤 Author
Manish Kurhe

🎓 B.Tech in AI & Data Science

💡 Interested in the intersection of AI, Web Technologies, and Simulation.
