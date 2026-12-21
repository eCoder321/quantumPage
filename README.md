# BlochVis

An interactive 3D visualizer for learning how quantum gates change a single qubit.

I built BlochVis as a personal project while taking my first steps in quantum computing. I wanted to see how the algebra in a gate matrix connects to the motion of a state on the Bloch sphere. BlochVis puts the geometry and the calculations side by side so you can build that intuition one gate at a time.

## What you can explore

- Rotate and zoom the Bloch sphere to inspect the state vector from different angles.
- Apply the identity, Pauli, Hadamard, and phase gates, or set an angle for an X, Y, or Z rotation.
- Expand **State Vector** to see complex amplitudes, Cartesian and spherical coordinates, and measurement probabilities.
- Open **Last Transformation** to see the gate matrix, intermediate calculations, and global-phase adjustment. **Step History** shows the most recent gates.

Built with TypeScript, React, Vite, Tailwind CSS, Three.js, React Three Fiber, Drei, and Math.js. Express serves the built app.

## Run locally

Use Node.js 24 and a browser with WebGL enabled. The simulator runs without an account or API key.

```sh
npm ci
npm run build
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Try a qubit

Expand **State Vector**, then apply the gates below. You'll see that a gate can change the qubit's direction without changing the displayed probabilities.

| Action | Where the vector points | Pr(\|0⟩) | Pr(\|1⟩) |
| --- | --- | ---: | ---: |
| Reset | North pole (+Z) | 100% | 0% |
| Apply Hadamard (H) | Equator (+X) | 50% | 50% |
| Apply Pauli-Z (Z) | Opposite side of the equator (−X) | 50% | 50% |

There is no automated test suite. For a quick manual check, reset again and apply Pauli-X twice. The first click should take the state to `|1⟩`, and the second should return it to `|0⟩`.
