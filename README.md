# Visual-Effects-and-Computer-Graphics
#!/bin/bash
# A simple script to create the directory structure and files for the Maya VFX Practicals repository.
# Run in your terminal with: bash setup_repository.sh

echo "Setting up the Maya VFX Practicals Repository..."

# Create directories
mkdir -p 06-Paint-Effects-Foliage-Fire-Smoke
mkdir -p 07-nParticles-Water-Smoke-Sparks
mkdir -p 08-nParticle-Swarms-Bubbles-Expressions
mkdir -p 09-Debris-Simulation-Python
mkdir -p 10-Motion-Tracking-Matchmover

echo "Directories created."

# --- Create Main README.md ---
cat > README.md <<'EOF'
# ✨ Maya VFX Practicals ✨

Welcome to the Maya VFX Practicals repository! This collection provides a series of step-by-step guides for creating awesome visual effects in Autodesk Maya. VFX artists of all levels can dive into topics ranging from Paint Effects and nParticles to advanced Python scripting and motion tracking.

---

## 📚 Table of Contents

Each practical is located in its own directory. Click the links below to jump straight to the guide!

| Practical | Topic                                                      | Guide Link                                                                                   |
| :-------: | :--------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
|    🎨 06   | Foliage, Fire, and Smoke with **Paint Effects** | [**View Guide**](./06-Paint-Effects-Foliage-Fire-Smoke/README.md)                              |
|    💧 07   | Water, Smoke, and Sparks with **nParticles** | [**View Guide**](./07-nParticles-Water-Smoke-Sparks/README.md)                                 |
|    🐝 08   | nParticle Swarms & Bubbles with **Expressions** | [**View Guide**](./08-nParticle-Swarms-Bubbles-Expressions/README.md)                          |
|    🧱 09   | Simulating Debris with **nDynamics & Python** | [**View Guide**](./09-Debris-Simulation-Python/README.md)                                      |
|    📹 10   | Motion Tracking with **MatchMover** | [**View Guide**](./10-Motion-Tracking-Matchmover/README.md)                                    |

---

## 🚀 Getting Started

### General Workflow
A few key things to keep in mind as you work through these practicals:

-   **📂 Maya Project:** Always start by setting up a proper Maya project (`File > Project Window`). This keeps all your scenes, source images, and scripts neatly organized.
-   **💾 Assets:** You are expected to provide your own assets where needed (e.g., image sequences for motion tracking).
-   **💻 Software Versions:** The techniques described here are fundamental and should work across most recent versions of Autodesk Maya.

> **Note:** This repository is for educational purposes. The scripts and expressions are provided as examples to demonstrate core concepts and may need to be adapted for production use.

---

## 👨‍💻 About the Creator

This collection of guides was put together by **S. Hari Krishna**.

-   **🔗 LinkedIn:** [www.linkedin.com/in/s-hari-krishna-8a7a15207](https://www.linkedin.com/in/s-hari-krishna-8a7a15207)
EOF
echo "Main README.md created."

# --- Create Practical 06 Files ---
cat > 06-Paint-Effects-Foliage-Fire-Smoke/README.md <<'EOF'
# Practical 6: Foliage, Fire, and Smoke with Paint Effects

Paint Effects is a powerful Maya feature that allows you to paint complex, animatable geometry and effects directly into your scene. It's excellent for creating organic elements like plants, fire, and smoke.

### Core Concepts

* **Brush:** The core of Paint Effects. A brush is a collection of settings that define the appearance and behavior of the strokes.
* **Stroke:** The curve or path along which the brush is applied.
* **Canvas:** The surface (or 3D space) you are painting on. You can paint on a 2D canvas or directly on 3D geometry.

---

### Step-by-Step Process

#### Part A: Creating Foliage (Trees & Grass)

1.  **Open the Content Browser:** Go to `Windows > General Editors > Content Browser`. This is where Maya's preset brushes are stored.
2.  **Find a Foliage Brush:** In the Content Browser, navigate to the `Paint Effects` tab. Look under folders like `Trees` or `Grasses`. Select a brush that suits your needs (e.g., `OakWhite.mel` or `GrassClumps.mel`).
3.  **Select the Brush:** Clicking on the brush preset will make it your active painting tool.
4.  **Paint in the Scene:**
    * Ensure no geometry is selected to paint on the grid.
    * Click and drag in your viewport. A tree or patch of grass will be "painted" into the scene. Each drag creates a new stroke.
5.  **Modify the Brush:**
    * Select a stroke you created.
    * Open the **Attribute Editor** (`Ctrl+A`).
    * Find the tab corresponding to the brush (e.g., `oakWhite1`).
    * Adjust parameters like `Global Scale` (to change size), `Tubes` (to control branches/leaves), and `Shading` (to change colors).

#### Part B: Creating Fire

1.  **Find a Fire Brush:** In the `Content Browser`, navigate to the `Fire` folder within Paint Effects. Select a brush like `fire.mel`.
2.  **Paint the Fire Stroke:** Click and drag to create the base fire effect. It will likely look static at first.
3.  **Animate the Fire:**
    * With the fire stroke selected, go to its brush settings in the Attribute Editor.
    * Under the `Tubes > Behavior > Turbulence` section, you will find settings that control the fire's motion.
    * A key attribute is `Turbulence`. Increasing this adds chaotic movement.
    * To make it flicker and move over time, you can set a simple expression. Right-click on an attribute like `Tube Rand` and select `Create New Expression`. An example expression could be: `fire1.tubeRand = time * 2;` This links the randomization to the timeline.
4.  **Adjust Shading:** In the `Shading` section, modify the `Color`, `Incandescence`, and `Transparency` ramps to get the look of fire you want—typically bright and opaque at the core, fading to a darker, more transparent color at the edges.

#### Part C: Creating Smoke

1.  **Find a Smoke Brush:** In the `Content Browser`, go to the `Weather` or `Effects` folder and select a smoke brush like `smoke.mel`.
2.  **Paint the Smoke Stroke:** Draw a path for your smoke.
3.  **Configure Behavior:**
    * Smoke needs to rise and dissipate. In the brush's Attribute Editor, go to `Tubes > Behavior`.
    * Set a small positive value for `Gravity` to make it rise (since gravity is inverted for tube growth).
    * Under `Turbulence`, add some noise to create a swirling effect.
4.  **Adjust Shading for Dissipation:**
    * In the `Shading` section, focus on the `Transparency` ramp.
    * Set the transparency to be opaque at the start (bottom) and fully transparent at the end (top). This will make the smoke appear to fade away as it rises.
    * Adjust the color ramp from a dark grey to a lighter grey.
EOF
echo "Practical 06 guide created."

# --- Create Practical 07 Files ---
cat > 07-nParticles-Water-Smoke-Sparks/README.md <<'EOF'
# Practical 7: Water, Smoke, and Sparks with nParticles

nParticles are part of Maya's Nucleus dynamics framework. They are versatile and can simulate a wide range of effects because they can interact with other Nucleus objects (like nCloth and nConstraints) and have built-in properties for liquids, collisions, and self-collisions.

### Core Concepts

* **Emitter:** The object that creates and releases particles into the scene.
* **nParticle Object:** The shape node that contains all the particles and their attributes.
* **Nucleus Solver:** The central "brain" that calculates all the dynamic interactions in the scene, including gravity, wind, and collisions.

---

### Step-by-Step Process

#### Part A: Creating Water

1.  **Set the FX Menu:** Ensure you are in the `FX` menu set.
2.  **Create an Emitter:**
    * Create a piece of geometry to emit from (e.g., a sphere or a plane).
    * With the geometry selected, go to `nParticles > Create nParticles > Emit from Object`.
    * In the options, set the **Emitter Type** to `Surface` or `Volume`.
3.  **Configure nParticle Properties:**
    * Select the newly created `nParticle1` object.
    * In the Attribute Editor, go to the `nParticleShape1` tab.
    * Under `Particle Size`, adjust the `Radius` to control the size of the particles.
    * Under `Liquid Simulation`, enable `Liquid Simulation`. This allows particles to clump together and behave like a fluid. Adjust `Viscosity` and `Surface Tension` to control how thick the liquid is.
    * Under `Shading`, change the `Particle Render Type` to `Blobby Surface (s/w)`. This will render the particles as a smooth, continuous mesh.
4.  **Create a Collider:**
    * Create a container for the water (e.g., a cube or a glass shape).
    * Select the container geometry and go to `nCloth > Create Passive Collider`. This makes the object solid so particles can interact with it.
5.  **Play the Simulation:** Rewind and play the timeline. Particles should emit and splash inside the container.

#### Part B: Creating Smoke

1.  **Create an Emitter:** As before, create a source geometry and an emitter (`nParticles > Emit from Object`).
2.  **Configure nParticle Properties for Smoke:**
    * Select the `nParticleShape1` object.
    * Under `Shading`, set the `Particle Render Type` to `Cloud (s/w)`. This gives the particles a soft, volumetric look.
    * Set the `Color` and `Incandescence` ramps to go from a dark color to a lighter one.
    * Set the `Opacity` ramp to fade from opaque to transparent over the particle's life.
3.  **Control Lifespan and Behavior:**
    * Under `Lifespan`, set `Lifespan Mode` to `Random Range`. Give it a lifespan of a few seconds (e.g., Lifespan: 2, Lifespan Random: 0.5) so the smoke dissipates.
    * In the `nucleus1` node (accessible via the Attribute Editor), adjust `Gravity` to a low negative value to make the smoke rise.
    * Add `Wind Direction` and `Wind Speed` to give the smoke movement.

#### Part C: Creating Sparks

1.  **Create an Emitter:** Create an emitter, perhaps a `Volume` emitter from a small sphere. Increase the `Rate (Particles/Sec)` significantly in the `emitter` node.
2.  **Configure nParticle Properties for Sparks:**
    * Select the `nParticleShape1` object.
    * Under `Shading`, set `Particle Render Type` to `Streak`. This is perfect for fast-moving sparks. You can also use `Points` or `Multipoint`.
    * Set the `Color` ramp to go from a bright yellow/orange to a dark red/black.
    * Enable `Color Accumulation` to create brighter cores where sparks are dense.
3.  **Add Dynamic Behavior:**
    * In the `nParticleShape1` node, under `Dynamic Properties`, add a little bit of `Drag` to slow the sparks down over time.
    * In the `nucleus1` node, set a strong `Gravity` to pull the sparks down.
    * Add a collider plane (floor) for the sparks to bounce off of. In the `nParticleShape1` node, adjust `Collide Strength` and `Bounce` to get the right effect.
EOF
echo "Practical 07 guide created."

# --- Create Practical 08 Files ---
cat > 08-nParticle-Swarms-Bubbles-Expressions/README.md <<'EOF'
# Practical 8: nParticle Swarms and Bubble Masses with Expressions

Maya's Expressions allow you to control attributes on a per-particle basis. This is incredibly powerful for creating complex, emergent behaviors that would be impossible with standard settings, such as insect swarms or realistic bubbles.

### Core Concepts

* **Expression Editor:** The window where you write and apply expressions (`Windows > Animation Editors > Expression Editor`).
* **Per-Particle Attribute:** An attribute that can have a different value for each individual particle in a system (e.g., `position`, `velocity`, `lifespanPP`).
* **Creation vs. Runtime Expressions:**
    * **Creation:** Runs only once when a particle is born. Used to set initial states.
    * **Runtime (Before/After Dynamics):** Runs on every frame for every particle. Used for continuous behavior.

---

### Step-by-Step Process

#### Part A: Generating nParticle Swarms (e.g., Insects)

1.  **Create a Basic nParticle System:**
    * Create a volume emitter (`nParticles > Create nParticles > Particle Tool`).
    * In the `nParticleShape1` node, set `Lifespan Mode` to `Live forever`.
2.  **Add Custom Per-Particle Attributes:**
    * With the `nParticleShape1` node selected, go to the Attribute Editor.
    * Under `Add Dynamic Attributes`, click the `General` button.
    * In the new window, select `Particle` and `Vector`. Name your attribute `goalPosition`. This will create a `goalPositionPP` attribute we can use in our expression.
3.  **Write the Swarm Expression:**
    * Open the Expression Editor.
    * Select `nParticleShape1` as the object and make sure `Runtime before dynamics` is selected for the expression type.
    * The goal is to make each particle seek a random goal, then pick a new one.

    ```mel
    // Get the particle's current position
    vector $currentPos = nParticleShape1.position;

    // If the particle is close to its goal, pick a new goal
    if (mag($currentPos - nParticleShape1.goalPositionPP) < 0.5)
    {
        // Pick a new random goal position within a 10-unit cube
        nParticleShape1.goalPositionPP = sphrand(10);
    }

    // Calculate the direction towards the goal and set velocity
    vector $toGoal = nParticleShape1.goalPositionPP - $currentPos;
    nParticleShape1.velocity = $toGoal * 0.5; // The multiplier controls speed
    ```
4.  **Apply and Test:** Click `Create` in the Expression Editor. Play the simulation. The particles should move around in a swarming pattern. You can add turbulence or noise for more variety.

#### Part B: Creating Bubble Masses

Bubbles in water have a few key behaviors: they rise, they get bigger as they rise (due to pressure change), and they wobble.

1.  **Create a Bubble Emitter:** Create a volume emitter at the bottom of a container (which should be a passive collider).
2.  **Set Initial Bubble Attributes:**
    * In the `nParticleShape1` node, under `Particle Size`, enable `Size Randomize`.
    * Set the `Particle Render Type` to `Sphere`.
3.  **Write the Bubble Expression:** We'll control the radius and add a wobble.
    * First, add a custom float per-particle attribute named `radiusRate`.
    * **Creation Expression:**
        ```mel
        // Give each bubble a random growth rate
        nParticleShape1.radiusRatePP = rand(0.01, 0.05);
        ```
    * **Runtime Expression:**
        ```mel
        // Increase the radius over time based on its custom rate
        nParticleShape1.radiusPP += nParticleShape1.radiusRatePP;

        // Add a wobble to the movement using the noise() function
        // This adds sideways velocity based on the particle's age
        float $wobble = noise(nParticleShape1.age * 5) * 0.5;
        nParticleShape1.velocity += <<$wobble, 0, 0>>;
        ```
4.  **Configure Nucleus Solver:**
    * In the `nucleus1` node, set `Gravity` to a negative value (e.g., -2) to make the bubbles rise.
    * Set `Air Density` to a low value to provide some resistance.
5.  **Apply and Test:** Create the expressions and play the simulation. The bubbles should rise, grow, and wobble.
EOF

cat > 08-nParticle-Swarms-Bubbles-Expressions/expressions.txt <<'EOF'
// --- Swarm Expression (Runtime) ---
// This expression creates a simple swarming behavior.
// Assumes a vector per-particle attribute named "goalPositionPP" has been created.

// Get the particle's current position
vector $currentPos = nParticleShape1.position;

// Check the distance to the goal. If it's small, pick a new goal.
if (mag($currentPos - nParticleShape1.goalPositionPP) < 0.5)
{
    // sphrand(n) returns a random vector within a sphere of radius n.
    nParticleShape1.goalPositionPP = sphrand(10);
    print("New goal picked!\\n");
}

// Calculate the vector pointing towards the goal
vector $toGoal = nParticleShape1.goalPositionPP - $currentPos;

// Set the velocity to move towards the goal.
// The multiplier controls the speed of the particles.
nParticleShape1.velocity = $toGoal * 0.5;


// --- Bubble Growth Expression (Runtime) ---
// This expression makes bubbles grow as they age.
// Assumes a float per-particle attribute named "radiusRatePP" has been created.

// Increase the per-particle radius by its growth rate each frame.
nParticleShape1.radiusPP += nParticleShape1.radiusRatePP;


// --- Bubble Wobble Expression (Runtime) ---
// This expression adds a side-to-side wobble to particles.

// The noise() function generates a pseudo-random value that varies smoothly.
// We use the particle's age as input to make the noise change over time.
// The multipliers control the frequency and amplitude of the wobble.
float $wobbleAmount = noise(nParticleShape1.age * 5) * 0.5;

// Add the wobble amount to the X component of the velocity vector.
nParticleShape1.velocity += <<$wobbleAmount, 0, 0>>;
EOF
echo "Practical 08 files created."

# --- Create Practical 09 Files ---
cat > 09-Debris-Simulation-Python/README.md <<'EOF'
# Practical 9: Simulating Semi-Rigid and Rigid Debris with Python

For debris, explosions, and destruction, Maya's nDynamics system (specifically nCloth and the Bullet Physics plugin) is ideal. Python scripting allows you to automate the setup process, which is crucial when dealing with hundreds or thousands of debris pieces.

### Core Concepts

* **nCloth:** While used for cloth, nCloth can be configured to be extremely rigid, making it suitable for simulating materials like metal, plastic, or wood.
* **Bullet Physics:** A powerful, open-source physics engine integrated into Maya. It is highly optimized for rigid body simulations and is often faster than nCloth for this purpose.
* **Proceduralism:** Using a script to generate and set up objects, rather than doing it manually. This saves time and allows for complex, repeatable results.

---

### Step-by-Step Process

#### Part A: Simulating Debris with nCloth

1.  **Model or Fracture Your Geometry:** Start with a piece of geometry you want to destroy (e.g., a wall). Use Maya's modeling tools or the `Effects > Shatter` tool to break it into multiple pieces.
2.  **Convert to nCloth:** Select all the shattered pieces and go to `nCloth > Create nCloth`.
3.  **Make it Rigid:**
    * With all the pieces still selected, go to the Attribute Editor and find the `nClothShape` tab.
    * Under `Dynamic Properties`, increase the following values significantly:
        * `Stretch Resistance:` 200+
        * `Compression Resistance:` 200+
        * `Bend Resistance:` 200+
    * Under `Collisions`, increase `Self Collide Width Scale` and `Thickness` to ensure stable collisions.
4.  **Create Colliders and Forces:**
    * Create a floor plane and make it a passive collider (`nCloth > Create Passive Collider`).
    * Create a force to start the simulation, like a `Fields/Solvers > Radial Field`. Place it near the debris and key its `Magnitude` from a high value to zero over a few frames to create an explosion.
5.  **Play the Simulation:** The pieces should now fly apart but behave like solid, rigid objects.

#### Part B: Automating with Python

Manually applying nCloth to 200 pieces is tedious. A script can do it instantly.

1.  **Open the Script Editor:** `Windows > General Editors > Script Editor`.
2.  **Prepare the Script:** The script below demonstrates the logic. It assumes your debris pieces are named with a common prefix (e.g., "debris_").

    ```python
    import maya.cmds as cmds

    def setup_debris_simulation():
        """
        Finds all objects named 'debris_*', converts them to rigid nCloth objects,
        and sets up a basic floor collider.
        """
        # Select all pieces of debris
        debris_pieces = cmds.ls('debris_*', type='transform')
        if not debris_pieces:
            cmds.warning("No debris pieces found. Name them 'debris_...'")
            return

        cmds.select(debris_pieces)

        # Create nCloth from the selection
        cmds.CreateNCloth(0)

        # Get the shape nodes to modify their properties
        cloth_nodes = cmds.ls(sl=True, dag=True, type='nCloth')

        # Set rigid properties
        for node in cloth_nodes:
            cmds.setAttr(node + ".stretchResistance", 200)
            cmds.setAttr(node + ".compressionResistance", 200)
            cmds.setAttr(node + ".bendResistance", 200)
            cmds.setAttr(node + ".mass", 2.0)
            cmds.setAttr(node + ".thickness", 0.05)

        # Create a floor collider
        floor = cmds.polyPlane(w=50, h=50, name="floor_collider")[0]
        cmds.move(0, -2, 0, floor)
        
        # *** CORRECTED PART ***
        # Make sure the floor is selected before making it a passive collider
        cmds.select(floor, replace=True)
        cmds.createPassiveNCloth()

        print(f"Setup complete for {len(debris_pieces)} debris pieces.")

    # Run the function
    setup_debris_simulation()
    ```

3.  **Execute the Script:**
    * Name your debris pieces correctly (e.g., `debris_001`, `debris_002`).
    * Copy the Python code into the Script Editor's Python tab.
    * Execute the script (`Ctrl+Enter`). It will automatically convert all debris pieces and create a floor.
EOF

cat > 09-Debris-Simulation-Python/simulate_debris.py <<'EOF'
import maya.cmds as cmds

def setup_debris_as_ncloth(debris_prefix="debris_", rigidity=200.0, mass=2.0):
    """
    This function finds all mesh objects in the scene with a given prefix,
    converts them into rigid nCloth objects, and creates a ground plane collider.

    Args:
        debris_prefix (str): The common starting name of your debris pieces
                             (e.g., "wallChunk_", "pCube_").
        rigidity (float): The value for stretch, compression, and bend resistance.
                          Higher values make the object more rigid.
        mass (float): The mass of each debris piece.
    """

    # 1. Find all debris pieces based on the prefix.
    # The '*' is a wildcard, so 'debris_*' finds 'debris_01', 'debris_02', etc.
    debris_list = cmds.ls(f'{debris_prefix}*', type='transform')

    if not debris_list:
        cmds.warning(f"No objects found with prefix '{debris_prefix}'. Please name your objects correctly.")
        return

    print(f"Found {len(debris_list)} pieces of debris.")

    # 2. Select the found pieces to apply nCloth to them.
    cmds.select(debris_list, replace=True)

    # 3. Create the nCloth nodes for all selected objects.
    # The command returns the new nodes, but we can also find them by type.
    cmds.CreateNCloth(0)

    # After creation, the cloth nodes are selected.
    # We find all nCloth nodes in the current selection.
    cloth_shape_nodes = cmds.ls(selection=True, dag=True, type='nCloth')

    if not cloth_shape_nodes:
        cmds.error("Failed to create nCloth nodes.")
        return

    print(f"Applying rigid settings to {len(cloth_shape_nodes)} nCloth nodes.")

    # 4. Loop through each created nCloth node and set its attributes to be rigid.
    for node in cloth_shape_nodes:
        try:
            cmds.setAttr(node + ".stretchResistance", rigidity)
            cmds.setAttr(node + ".compressionResistance", rigidity)
            cmds.setAttr(node + ".bendResistance", rigidity)
            cmds.setAttr(node + ".mass", mass)

            # Collision attributes are important for stability.
            cmds.setAttr(node + ".thickness", 0.05)
            cmds.setAttr(node + ".selfCollideWidthScale", 1.0)
            cmds.setAttr(node + ".collide", 1)
            cmds.setAttr(node + ".selfCollide", 1)
        except Exception as e:
            cmds.warning(f"Could not set attributes for {node}. Error: {e}")


    # 5. Create a ground plane and make it a passive collider.
    if not cmds.objExists('ground_collider'):
        ground_plane = cmds.polyPlane(width=50, height=50, subdivisionsX=1, subdivisionsY=1, name="ground_collider")[0]
        cmds.move(0, 0, 0, ground_plane) # Position it at the origin
        print(f"Created ground plane: {ground_plane}")

        # Select the ground plane to make it a passive collider
        cmds.select(ground_plane, replace=True)
        cmds.createPassiveNCloth()
    else:
        print("Ground collider already exists.")

    # 6. Clear selection and confirm completion.
    cmds.select(clear=True)
    print("Debris simulation setup is complete.")


# --- HOW TO USE ---
# 1. Prepare your scene:
#    - Create or import your geometry.
#    - Break it into pieces using Shatter or manual modeling.
#    - Rename all the pieces so they start with the same prefix (e.g., "debris_01", "debris_02").
# 2. Copy this script into the Maya Script Editor (Python tab).
# 3. Change the prefix in the function call below if you used a different one.
# 4. Run the script (Ctrl + Enter).

# Example function call:
setup_debris_as_ncloth(debris_prefix="debris_", rigidity=250.0, mass=2.5)
EOF
echo "Practical 09 files created."

# --- Create Practical 10 Files ---
cat > 10-Motion-Tracking-Matchmover/README.md <<'EOF'
# Practical 10: Motion Tracking with MatchMover

Matchmoving, or motion tracking, is the process of extracting 3D camera motion and other 3D information from 2D live-action footage. This allows you to composite 3D elements (like characters, vehicles, or effects) seamlessly into a real-world shot. Autodesk MatchMover is a dedicated tool for this process.

### Core Concepts

* **Tracker:** A high-contrast point or feature in the footage that can be followed from frame to frame.
* **2D Track:** The 2D path of a tracker across the duration of the shot.
* **3D Solve:** The mathematical process where the software calculates the 3D position of the camera and the trackers (creating a 3D point cloud) based on their 2D movements and parallax.
* **Parallax:** The apparent motion of objects in the foreground moving faster than objects in the background. Parallax is essential for a successful 3D solve. A camera that only rotates (pans/tilts) but doesn't move will not have parallax and is harder to solve.

---

### Step-by-Step Workflow

This is a general workflow. The specifics can vary based on the shot's complexity.

#### 1. Import and Prepare Footage

* **Open MatchMover.**
* Go to `File > Load Sequence` and select the first frame of your image sequence (e.g., `shot_01.0001.jpg`). MatchMover will import the entire sequence.
* **Set Frame Rate and Camera Parameters:** Ensure the frame rate matches your footage. If you know the camera's focal length or sensor size from the shoot, enter it in the camera parameters. This will lead to a more accurate solve. If not, the software will try to estimate it.

#### 2. Automatic Tracking

* The easiest way to start is with an automatic track.
* Go to `Tracking > Automatic Tracking`.
* The software will analyze the footage and automatically place trackers on high-contrast features, tracking them through the shot.
* Review the tracks. You will often see good tracks (long, stable green lines) and bad tracks (short, erratic, or jumpy lines).

#### 3. Manual Tracking and Cleanup

* **Delete Bad Tracks:** It's crucial to remove trackers that didn't follow their feature correctly. You can select and delete them.
* **Add Manual Tracks:** If the automatic tracker missed important areas (especially areas where you plan to place 3D objects), you must add manual trackers.
    * Go to a frame, find a feature, and click `Tracking > Add Track`.
    * A tracker window will pop up showing a magnified view.
    * Use the playback controls in this window to step through the footage frame by frame, ensuring the tracker stays locked onto the feature.

#### 4. Solve the Camera

* Once you have a good distribution of long, accurate tracks, you can solve the camera.
* Go to `3D Scene > Camera Solve`.
* MatchMover will run its calculations. A progress bar will show the status.
* After the solve, you will see a **Solve Error** value. This is a measure of accuracy (in pixels). A good solve typically has an error below 0.5 pixels. If the error is high, you need to go back and improve your tracks.

#### 5. Set Up the 3D Scene (Coordinate System)

* The solved scene will be floating arbitrarily in 3D space. You need to define the ground plane and origin.
* Select a few trackers that you know are on the ground.
* Go to `3D Scene > Coordinate System > Set from Selection`. Choose `Set as XY Plane` or `Set as XZ Plane` depending on your coordinate system preference (Maya uses Y-up, so XZ is often the ground).
* You can also select a single tracker to define the world `Origin`.

#### 6. Export the Scene

* The final step is to export the solved camera and 3D point cloud.
* Go to `File > Export 3D Scene`.
* Choose a format that your 3D application can read. For Maya, the `.ma` (Maya ASCII) format is best.
* Save the file.

#### 7. Import into Maya

* In Maya, go to `File > Open Scene` and select the `.ma` file you exported.
* You will now have your animated camera and a set of locators representing your 3D tracked points.
* You can create a `polyPlane` at the origin to verify the ground, and when you play back the animation, your 3D elements will look perfectly locked to the footage.
EOF

cat > 10-Motion-Tracking-Matchmover/process_checklist.txt <<'EOF'
# MatchMover Process Checklist

Use this checklist to ensure you cover all the key steps for a successful track.

## 1. Pre-Production & Setup
- [ ] Load Image Sequence (`File > Load Sequence`)
- [ ] Verify Frame Rate and Range
- [ ] Input known camera parameters (Focal Length, Film Back/Sensor Size) if available.

## 2. Tracking
- [ ] Run Automatic Tracking (`Tracking > Automatic Tracking`).
- [ ] Review generated tracks.
- [ ] Delete short, inaccurate, or jumping tracks.
- [ ] Manually add tracks in areas of interest or where auto-tracking failed.
- [ ] Ensure good parallax (trackers at different depths from the camera).
- [ ] Ensure tracks are long and stable throughout the shot.

## 3. Solving
- [ ] Run Camera Solve (`3D Scene > Camera Solve`).
- [ ] Check the solve error. Aim for an error below 0.5.
- [ ] If error is high, refine tracks (delete bad ones, add more good ones) and re-solve.

## 4. Scene Orientation
- [ ] Select 3 or more co-planar trackers (e.g., on the floor).
- [ ] Set the coordinate system using the selection (`3D Scene > Coordinate System`).
    - [ ] Set Ground Plane (e.g., XZ Plane for Maya).
    - [ ] Set Origin.
    - [ ] Set Axis (if needed).
- [ ] Create a test object (e.g., a cube) to verify that it "sticks" to the ground when playing back.

## 5. Export
- [ ] Export the 3D Scene (`File > Export 3D Scene`).
- [ ] Choose the correct format for your target software (e.g., Maya ASCII `.ma`).
- [ ] Save the file.

## 6. Import & Final Check
- [ ] Open the exported file in your 3D application (e.g., Maya).
- [ ] Verify that the camera animation and point cloud (locators) have been imported correctly.
- [ ] Set up an image plane with your original footage to confirm the track.
EOF
echo "Practical 10 files created."

# --- Final Message ---
echo "---"
echo "Repository setup complete."
echo "Created by: S. Hari Krishna"
echo "LinkedIn: www.linkedin.com/in/s-hari-krishna-8a7a15207"
echo "---"

