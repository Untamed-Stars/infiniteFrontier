import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.180.0/build/three.module.js";

/*
  INFINITE FRONTIER
  Core runtime: deterministic local system, planetary environment,
  first-person exploration, spacecraft flight, and in-world interaction.

  The universe generator is coordinate/seed based. Persistent world
  changes are kept separately from generated baseline data so the
  universe can expand without storing every generated object.
*/

// -----------------------------------------------------------------------------
// DOM
// -----------------------------------------------------------------------------

const app = document.querySelector("#app");

function element(tag, id, parent, className = "") {
  const node = document.createElement(tag);
  if (id) node.id = id;
  if (className) node.className = className;
  if (parent) parent.appendChild(node);
  return node;
}

const ui = element("div", "interface", app);
const identity = element("section", "identity", ui, "panel");
element("div", "game-title", identity).textContent = "INFINITE FRONTIER";
const locationText = element("div", "location", identity);
locationText.textContent = "UNKNOWN REGION";

const telemetry = element("section", "telemetry", ui, "panel");
const objective = element("section", "objective", ui, "panel");
element("div", "objective-label", objective).textContent = "PERSONAL LOG";
const objectiveText = element("div", "objective-text", objective);
const prompt = element("div", "prompt", ui);
const crosshair = element("div", "crosshair", ui);

const intro = element("section", "intro", ui);
const introCard = element("div", "intro-card", intro);
element("div", "intro-kicker", introCard).textContent = "FRONTIER EXPEDITION // UNKNOWN RECORD";
element("h1", null, introCard).textContent = "INFINITE FRONTIER";
const introCopy = element("p", null, introCard);
introCopy.textContent =
  "You wake beneath an unfamiliar sky. Your suit is active. Your ship is damaged. Your identity record is blank.";
const startButton = element("button", "start", introCard);
startButton.textContent = "BEGIN EXPEDITION";
const controlsText = element("div", "controls", introCard);
controlsText.textContent =
  "WASD  MOVE / FLY     MOUSE  LOOK     SHIFT  SPRINT / BOOST\nE  INTERACT     SPACE  JUMP / THRUST     ESC  RELEASE MOUSE";

// -----------------------------------------------------------------------------
// Deterministic generation
// -----------------------------------------------------------------------------

function hashString(value) {
  let h = 2166136261;
  for (let i = 0; i < value.length; i++) {
    h ^= value.charCodeAt(i);
    h = Math.imul(h, 16777619);
  }
  return h >>> 0;
}

function randomFrom(seed) {
  let state = seed >>> 0;
  return () => {
    state += 0x6D2B79F5;
    let t = state;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function noise3(x, y, z, seed) {
  const ix = Math.floor(x), iy = Math.floor(y), iz = Math.floor(z);
  const fx = x - ix, fy = y - iy, fz = z - iz;
  const fade = t => t * t * (3 - 2 * t);
  const lerp = (a, b, t) => a + (b - a) * t;
  const sample = (a, b, c) => {
    const n = hashString(`${a},${b},${c},${seed}`);
    return (n / 4294967295) * 2 - 1;
  };
  const u = fade(fx), v = fade(fy), w = fade(fz);
  const x00 = lerp(sample(ix, iy, iz), sample(ix + 1, iy, iz), u);
  const x10 = lerp(sample(ix, iy + 1, iz), sample(ix + 1, iy + 1, iz), u);
  const x01 = lerp(sample(ix, iy, iz + 1), sample(ix + 1, iy, iz + 1), u);
  const x11 = lerp(sample(ix, iy + 1, iz + 1), sample(ix + 1, iy + 1, iz + 1), u);
  return lerp(lerp(x00, x10, v), lerp(x01, x11, v), w);
}

class SeededUniverse {
  constructor(seed) {
    this.seed = seed;
    this.random = randomFrom(hashString(seed));
    this.changes = new Map();
  }

  createSystem(coordinates = [0, 0, 0]) {
    const key = coordinates.join(":");
    const seed = hashString(`${this.seed}:${key}`);
    const random = randomFrom(seed);
    const starTypes = ["G", "K", "F", "M"];
    const star = {
      name: "Asterion",
      type: starTypes[Math.floor(random() * starTypes.length)],
      luminosity: 0.65 + random() * 0.8,
      colour: new THREE.Color().setHSL(0.08 + random() * 0.1, 0.55, 0.65)
    };

    const planetCount = 4 + Math.floor(random() * 5);
    const planets = [];
    for (let i = 0; i < planetCount; i++) {
      const kind = i === 0 ? "temperate" : ["arid", "oceanic", "frozen", "volcanic", "barren"][Math.floor(random() * 5)];
      planets.push({
        id: `${key}:planet:${i}`,
        name: ["Vesper", "Nacre", "Orison", "Caligo", "Ilyr", "Serein", "Thalen", "Morrow"][i],
        kind,
        radius: 68 + random() * 35,
        orbit: 250 + i * 125 + random() * 45,
        rotation: 0.00015 + random() * 0.0004,
        seed: seed + i * 7919,
        atmosphere: kind !== "barren",
        temperature: Math.round(-90 + random() * 180)
      });
    }

    return {
      id: key,
      name: "ASTERION SYSTEM",
      seed,
      star,
      planets,
      station: {
        id: `${key}:station:0`,
        name: "Wayfarer Exchange",
        orbit: 185,
        registered: false
      }
    };
  }

  saveChange(id, value) {
    this.changes.set(id, value);
  }

  getChange(id) {
    return this.changes.get(id);
  }
}

const universe = new SeededUniverse("INFINITE-FRONTIER-2026");
const system = universe.createSystem([0, 0, 0]);

// -----------------------------------------------------------------------------
// Three.js scene
// -----------------------------------------------------------------------------

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x030711);
scene.fog = new THREE.FogExp2(0x07111d, 0.00018);

const camera = new THREE.PerspectiveCamera(75, innerWidth / innerHeight, 0.08, 200000);
camera.rotation.order = "YXZ";

const renderer = new THREE.WebGLRenderer({
  antialias: true,
  powerPreference: "high-performance",
  logarithmicDepthBuffer: true
});
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;
app.prepend(renderer.domElement);

const world = new THREE.Group();
scene.add(world);

const ambient = new THREE.HemisphereLight(0x9dbbd7, 0x1c2530, 0.55);
scene.add(ambient);

const sunLight = new THREE.DirectionalLight(0xffe4bd, 3.2);
sunLight.position.set(500, 240, 250);
scene.add(sunLight);

// Starfield, generated from a stable seed.
const starRandom = randomFrom(hashString("ASTERION-STARFIELD"));
const starPositions = [];
const starColours = [];
for (let i = 0; i < 6500; i++) {
  const direction = new THREE.Vector3(
    starRandom() * 2 - 1,
    starRandom() * 2 - 1,
    starRandom() * 2 - 1
  ).normalize();
  const radius = 9000 + starRandom() * 45000;
  starPositions.push(direction.x * radius, direction.y * radius, direction.z * radius);
  const tint = new THREE.Color().setHSL(0.52 + starRandom() * 0.15, 0.25, 0.65 + starRandom() * 0.3);
  starColours.push(tint.r, tint.g, tint.b);
}
const starGeometry = new THREE.BufferGeometry();
starGeometry.setAttribute("position", new THREE.Float32BufferAttribute(starPositions, 3));
starGeometry.setAttribute("color", new THREE.Float32BufferAttribute(starColours, 3));
const starfield = new THREE.Points(
  starGeometry,
  new THREE.PointsMaterial({ size: 1.7, vertexColors: true, sizeAttenuation: false })
);
scene.add(starfield);

// -----------------------------------------------------------------------------
// Planet generation
// -----------------------------------------------------------------------------

function terrainHeight(direction, seed) {
  const x = direction.x, y = direction.y, z = direction.z;
  const broad = noise3(x * 3.4 + 10, y * 3.4, z * 3.4, seed);
  const mid = noise3(x * 9.5, y * 9.5 + 12, z * 9.5, seed + 1);
  const fine = noise3(x * 26, y * 26, z * 26, seed + 2);
  return broad * 8.5 + mid * 3.2 + fine * 0.9;
}

function makePlanet(data) {
  const group = new THREE.Group();
  group.name = data.name;
  group.userData.planetData = data;

  const geometry = new THREE.SphereGeometry(data.radius, 160, 112);
  const position = geometry.attributes.position;
  const colours = [];

  const palettes = {
    temperate: [[0.10, 0.20, 0.17], [0.20, 0.31, 0.24], [0.34, 0.39, 0.30], [0.47, 0.46, 0.39]],
    arid: [[0.22, 0.12, 0.08], [0.42, 0.24, 0.13], [0.58, 0.38, 0.22], [0.70, 0.56, 0.37]],
    oceanic: [[0.025, 0.12, 0.19], [0.04, 0.25, 0.34], [0.12, 0.36, 0.39], [0.45, 0.48, 0.39]],
    frozen: [[0.22, 0.31, 0.39], [0.42, 0.52, 0.60], [0.67, 0.73, 0.76], [0.86, 0.88, 0.88]],
    volcanic: [[0.07, 0.055, 0.05], [0.19, 0.11, 0.08], [0.36, 0.18, 0.09], [0.56, 0.29, 0.12]],
    barren: [[0.16, 0.17, 0.18], [0.26, 0.27, 0.27], [0.38, 0.37, 0.35], [0.52, 0.50, 0.46]]
  };
  const palette = palettes[data.kind];

  for (let i = 0; i < position.count; i++) {
    const v = new THREE.Vector3().fromBufferAttribute(position, i).normalize();
    const height = terrainHeight(v, data.seed);
    v.multiplyScalar(data.radius + height);
    position.setXYZ(i, v.x, v.y, v.z);

    const level = THREE.MathUtils.clamp((height + 12) / 25, 0, 0.999);
    const band = Math.floor(level * (palette.length - 1));
    const blend = level * (palette.length - 1) - band;
    const a = palette[band], b = palette[Math.min(band + 1, palette.length - 1)];
    const colour = new THREE.Color(
      THREE.MathUtils.lerp(a[0], b[0], blend),
      THREE.MathUtils.lerp(a[1], b[1], blend),
      THREE.MathUtils.lerp(a[2], b[2], blend)
    );
    if (data.kind === "temperate" && height > 8) colour.lerp(new THREE.Color(0x8d9691), 0.35);
    colours.push(colour.r, colour.g, colour.b);
  }

  geometry.setAttribute("color", new THREE.Float32BufferAttribute(colours, 3));
  geometry.computeVertexNormals();

  const material = new THREE.MeshStandardMaterial({
    vertexColors: true,
    roughness: 0.94,
    metalness: 0.02
  });
  const surface = new THREE.Mesh(geometry, material);
  surface.receiveShadow = true;
  group.add(surface);

  if (data.atmosphere) {
    const atmosphere = new THREE.Mesh(
      new THREE.SphereGeometry(data.radius + 3.5, 96, 64),
      new THREE.MeshBasicMaterial({
        color: data.kind === "oceanic" ? 0x6db6c9 : 0x9ab8c9,
        transparent: true,
        opacity: 0.075,
        side: THREE.BackSide,
        blending: THREE.AdditiveBlending,
        depthWrite: false
      })
    );
    group.add(atmosphere);
  }

  return group;
}

// Initial landing world.
const homeData = system.planets[0];
homeData.kind = "temperate";
homeData.name = "VESPER";
homeData.radius = 90;
const planet = makePlanet(homeData);
planet.position.set(0, 0, 0);
world.add(planet);

// Orbiting moon.
const moonGeometry = new THREE.SphereGeometry(17, 48, 32);
const moon = new THREE.Mesh(
  moonGeometry,
  new THREE.MeshStandardMaterial({ color: 0x747b83, roughness: 1 })
);
moon.position.set(245, 48, -70);
world.add(moon);

// Star.
const star = new THREE.Mesh(
  new THREE.SphereGeometry(38, 48, 32),
  new THREE.MeshBasicMaterial({ color: system.star.colour })
);
star.position.set(1100, 180, -800);
world.add(star);

const starGlow = new THREE.Mesh(
  new THREE.SphereGeometry(48, 32, 24),
  new THREE.MeshBasicMaterial({ color: 0xffbd7c, transparent: true, opacity: 0.08, side: THREE.BackSide })
);
star.position.copy(star.position);
star.add(starGlow);

// -----------------------------------------------------------------------------
// Station: physical exterior and docking approach
// -----------------------------------------------------------------------------

function makeStation() {
  const station = new THREE.Group();
  station.name = system.station.name;

  const hull = new THREE.MeshStandardMaterial({ color: 0x687887, metalness: 0.75, roughness: 0.38 });
  const darkHull = new THREE.MeshStandardMaterial({ color: 0x1b2935, metalness: 0.8, roughness: 0.42 });
  const light = new THREE.MeshStandardMaterial({ color: 0x79c8db, emissive: 0x1d7188, emissiveIntensity: 1.4 });
  const core = new THREE.Mesh(new THREE.CylinderGeometry(12, 12, 62, 24), hull);
  core.rotation.z = Math.PI / 2;
  station.add(core);

  const ring = new THREE.Mesh(new THREE.TorusGeometry(42, 4.5, 12, 96), darkHull);
  ring.rotation.y = Math.PI / 2;
  station.add(ring);

  const innerRing = new THREE.Mesh(new THREE.TorusGeometry(25, 2.2, 10, 72), hull);
  innerRing.rotation.y = Math.PI / 2;
  station.add(innerRing);

  const hub = new THREE.Mesh(new THREE.SphereGeometry(17, 24, 20), hull);
  station.add(hub);

  for (let i = 0; i < 8; i++) {
    const angle = (i / 8) * Math.PI * 2;
    const module = new THREE.Mesh(new THREE.BoxGeometry(18, 9, 13), hull);
    module.position.set(Math.cos(angle) * 34, Math.sin(angle) * 34, 0);
    module.rotation.z = angle;
    station.add(module);

    const windowStrip = new THREE.Mesh(new THREE.BoxGeometry(9, 1.1, 13.2), light);
    windowStrip.position.copy(module.position);
    windowStrip.rotation.z = angle;
    station.add(windowStrip);
  }

  const dockingMouth = new THREE.Mesh(
    new THREE.CylinderGeometry(15, 15, 32, 32, 1, true),
    darkHull
  );
  dockingMouth.rotation.z = Math.PI / 2;
  dockingMouth.position.x = 47;
  station.add(dockingMouth);

  const approachBeacon = new THREE.PointLight(0x69c8e4, 30, 130);
  approachBeacon.position.set(64, 0, 0);
  station.add(approachBeacon);

  return station;
}

const station = makeStation();
station.position.set(185, 0, -30);
world.add(station);

// -----------------------------------------------------------------------------
// Ship
// -----------------------------------------------------------------------------

function makeShip() {
  const ship = new THREE.Group();
  ship.name = "EXPEDITION VESSEL";

  const bodyMaterial = new THREE.MeshStandardMaterial({
    color: 0x9aa8b3,
    metalness: 0.72,
    roughness: 0.32
  });
  const darkMaterial = new THREE.MeshStandardMaterial({
    color: 0x263746,
    metalness: 0.7,
    roughness: 0.42
  });
  const glassMaterial = new THREE.MeshPhysicalMaterial({
    color: 0x4b8298,
    metalness: 0.35,
    roughness: 0.12,
    transmission: 0.12,
    transparent: true,
    opacity: 0.78
  });
  const engineMaterial = new THREE.MeshBasicMaterial({ color: 0x76d5ff });

  const fuselage = new THREE.Mesh(new THREE.CapsuleGeometry(3.2, 14, 6, 12), bodyMaterial);
  fuselage.rotation.x = Math.PI / 2;
  ship.add(fuselage);

  const nose = new THREE.Mesh(new THREE.ConeGeometry(3.2, 8, 12), bodyMaterial);
  nose.rotation.x = -Math.PI / 2;
  nose.position.z = -11;
  ship.add(nose);

  const cockpit = new THREE.Mesh(new THREE.SphereGeometry(3.4, 24, 16), glassMaterial);
  cockpit.scale.set(1.15, 0.8, 1.5);
  cockpit.position.set(0, 2.1, -3.5);
  ship.add(cockpit);

  for (const side of [-1, 1]) {
    const wing = new THREE.Mesh(new THREE.BoxGeometry(13, 0.8, 5), bodyMaterial);
    wing.position.set(side * 6.5, -0.2, 2.2);
    wing.rotation.y = side * -0.12;
    ship.add(wing);

    const engine = new THREE.Mesh(new THREE.CylinderGeometry(1.1, 1.5, 4, 12), darkMaterial);
    engine.rotation.x = Math.PI / 2;
    engine.position.set(side * 4.2, -0.3, 8);
    ship.add(engine);

    const glow = new THREE.Mesh(new THREE.SphereGeometry(1, 12, 10), engineMaterial);
    glow.position.set(side * 4.2, -0.3, 10.3);
    ship.add(glow);
  }

  const tail = new THREE.Mesh(new THREE.BoxGeometry(0.8, 5, 4), darkMaterial);
  tail.position.set(0, 2.5, 6);
  ship.add(tail);

  ship.userData.engineGlows = [];
  ship.traverse(child => {
    if (child.material === engineMaterial) ship.userData.engineGlows.push(child);
  });
  return ship;
}

const ship = makeShip();
world.add(ship);

// -----------------------------------------------------------------------------
// Player and movement
// -----------------------------------------------------------------------------

const player = {
  mode: "walking",
  position: new THREE.Vector3(0, 0, homeData.radius + terrainHeight(new THREE.Vector3(0, 0, 1), homeData.seed) + 1.8),
  velocity: new THREE.Vector3(),
  yaw: 0,
  pitch: 0,
  grounded: true,
  health: 100,
  suit: 100,
  speed: 5.2,
  sprint: 9.2
};

const shipState = {
  position: new THREE.Vector3(0, 0, 112),
  velocity: new THREE.Vector3(),
  yaw: 0,
  pitch: 0,
  roll: 0,
  throttle: 0,
  maxSpeed: 90,
  docked: false
};
ship.position.copy(shipState.position);

const keys = new Set();
let pointerLocked = false;
let started = false;
let lastTime = performance.now();

window.addEventListener("keydown", event => {
  keys.add(event.code);
  if (["Space", "ArrowUp", "ArrowDown"].includes(event.code)) event.preventDefault();
  if (event.code === "KeyE" && !event.repeat) interact();
});
window.addEventListener("keyup", event => keys.delete(event.code));

renderer.domElement.addEventListener("click", () => {
  if (started && !pointerLocked) renderer.domElement.requestPointerLock();
});
document.addEventListener("pointerlockchange", () => {
  pointerLocked = document.pointerLockElement === renderer.domElement;
});

document.addEventListener("mousemove", event => {
  if (!pointerLocked) return;
  const sensitivity = 0.0021;
  if (player.mode === "walking") {
    player.yaw -= event.movementX * sensitivity;
    player.pitch -= event.movementY * sensitivity;
    player.pitch = THREE.MathUtils.clamp(player.pitch, -1.48, 1.48);
  } else {
    shipState.yaw -= event.movementX * sensitivity;
    shipState.pitch -= event.movementY * sensitivity;
    shipState.pitch = THREE.MathUtils.clamp(shipState.pitch, -1.35, 1.35);
  }
});

function getSurfaceNormal(position) {
  return position.clone().normalize();
}

function updateWalking(dt) {
  const normal = getSurfaceNormal(player.position);
  const forward = new THREE.Vector3(-Math.sin(player.yaw), 0, -Math.cos(player.yaw));
  const right = new THREE.Vector3(Math.cos(player.yaw), 0, -Math.sin(player.yaw));
  const move = new THREE.Vector3();

  if (keys.has("KeyW")) move.add(forward);
  if (keys.has("KeyS")) move.sub(forward);
  if (keys.has("KeyD")) move.add(right);
  if (keys.has("KeyA")) move.sub(right);
  move.addScaledVector(normal, -move.dot(normal));

  if (move.lengthSq() > 0) move.normalize();
  const sprinting = keys.has("ShiftLeft") || keys.has("ShiftRight");
  const speed = sprinting ? player.sprint : player.speed;

  player.velocity.lerp(move.multiplyScalar(speed), Math.min(1, dt * 9));
  player.position.addScaledVector(player.velocity, dt);

  const radius = homeData.radius + terrainHeight(normal, homeData.seed);
  player.position.copy(player.position.normalize().multiplyScalar(radius + 1.8));

  const tangentForward = new THREE.Vector3(0, 0, -1).applyAxisAngle(new THREE.Vector3(0, 1, 0), player.yaw);
  tangentForward.addScaledVector(normal, -tangentForward.dot(normal)).normalize();
  const look = player.position.clone().addScaledVector(tangentForward, 10);
  camera.position.copy(player.position).addScaledVector(normal, 1.5);
  camera.lookAt(look);
  camera.rotation.z = 0;
  camera.rotateX(player.pitch);

  // Walking is currently constrained to the initial landing region.
  // The same surface coordinate model is used by planetary streaming.
}

function updateFlight(dt) {
  const forward = new THREE.Vector3(0, 0, -1)
    .applyEuler(new THREE.Euler(shipState.pitch, shipState.yaw, shipState.roll, "YXZ"));
  const right = new THREE.Vector3(1, 0, 0)
    .applyEuler(new THREE.Euler(shipState.pitch, shipState.yaw, shipState.roll, "YXZ"));
  const up = new THREE.Vector3(0, 1, 0)
    .applyEuler(new THREE.Euler(shipState.pitch, shipState.yaw, shipState.roll, "YXZ"));

  if (keys.has("KeyW")) shipState.throttle = Math.min(1, shipState.throttle + dt * 0.65);
  if (keys.has("KeyS")) shipState.throttle = Math.max(-0.25, shipState.throttle - dt * 0.8);
  if (keys.has("Space")) shipState.velocity.addScaledVector(up, 24 * dt);
  if (keys.has("ControlLeft")) shipState.velocity.addScaledVector(up, -24 * dt);

  const desired = forward.clone().multiplyScalar(shipState.throttle * shipState.maxSpeed);
  shipState.velocity.lerp(desired, Math.min(1, dt * 0.45));
  shipState.position.addScaledVector(shipState.velocity, dt);

  if (keys.has("KeyA")) shipState.roll = THREE.MathUtils.lerp(shipState.roll, 0.45, dt * 2);
  else if (keys.has("KeyD")) shipState.roll = THREE.MathUtils.lerp(shipState.roll, -0.45, dt * 2);
  else shipState.roll = THREE.MathUtils.lerp(shipState.roll, 0, dt * 1.5);

  ship.position.copy(shipState.position);
  ship.rotation.set(shipState.pitch, shipState.yaw, shipState.roll, "YXZ");

  camera.position.copy(shipState.position).add(new THREE.Vector3(0, 2.6, -1.4).applyEuler(ship.rotation));
  camera.rotation.set(shipState.pitch, shipState.yaw, shipState.roll, "YXZ");
}

// -----------------------------------------------------------------------------
// Interactions
// -----------------------------------------------------------------------------

let registeredAtStation = false;
let journal = "You have no memory of arriving here. Your ship is nearby. Find a way to restore its systems.";

function setObjective(text) {
  journal = text;
  objectiveText.textContent = text;
}

function distance(a, b) {
  return a.distanceTo(b);
}

function interact() {
  if (player.mode === "walking") {
    const shipDistance = distance(player.position, shipState.position);
    if (shipDistance < 24) {
      player.mode = "flying";
      shipState.position.copy(ship.position);
      shipState.velocity.set(0, 0, 0);
      shipState.throttle = 0;
      setObjective("Ship systems online. Reach the orbital station and investigate the signal.");
      return;
    }
    const stationDistance = distance(player.position, station.position);
    if (stationDistance < 35) {
      registeredAtStation = true;
      system.station.registered = true;
      universe.saveChange(system.station.id, { registered: true });
      setObjective("Station network registered. The Wayfarer Exchange has been added to your navigation records.");
      return;
    }
  } else {
    const stationDistance = distance(shipState.position, station.position);
    if (stationDistance < 58 && shipState.velocity.length() < 18) {
      shipState.docked = true;
      shipState.position.copy(station.position).add(new THREE.Vector3(0, 0, 0));
      shipState.velocity.set(0, 0, 0);
      player.mode = "walking";
      player.position.set(station.position.x + 55, station.position.y, station.position.z);
      setObjective("Docking clamps engaged. The station is not yet registered. Explore the hangar and find its transport terminal.");
      return;
    }

    const planetDistance = distance(shipState.position, planet.position);
    if (planetDistance < homeData.radius + 18 && shipState.velocity.length() < 12) {
      player.mode = "walking";
      shipState.docked = false;
      const normal = shipState.position.clone().sub(planet.position).normalize();
      player.position.copy(normal.multiplyScalar(homeData.radius + terrainHeight(normal, homeData.seed) + 2));
      player.yaw = Math.atan2(-normal.x, -normal.z);
      setObjective("You are back on Vesper. The signal remains unexplained.");
      return;
    }
  }
}

// -----------------------------------------------------------------------------
// HUD and world state
// -----------------------------------------------------------------------------

function updateHUD() {
  const altitude = Math.max(0, distance(
    player.mode === "walking" ? player.position : shipState.position,
    planet.position
  ) - homeData.radius);

  const speed = player.mode === "walking"
    ? player.velocity.length()
    : shipState.velocity.length();

  locationText.textContent = player.mode === "walking"
    ? "VESPER // SURFACE"
    : "ASTERION SYSTEM // FLIGHT";

  telemetry.textContent =
    `MODE  ${player.mode.toUpperCase()}<br>` +
    `VELOCITY  ${speed.toFixed(1)} m/s<br>` +
    `ALTITUDE  ${altitude.toFixed(1)} m<br>` +
    `SUIT INTEGRITY  ${player.suit.toFixed(0)}%`;

  const shipDistance = distance(
    player.mode === "walking" ? player.position : shipState.position,
    shipState.position
  );
  const stationDistance = distance(
    player.mode === "walking" ? player.position : shipState.position,
    station.position
  );

  let promptText = "";
  if (player.mode === "walking" && shipDistance < 24) promptText = "[ E ]  BOARD EXPEDITION VESSEL";
  else if (player.mode === "walking" && stationDistance < 35) promptText = "[ E ]  REGISTER STATION NETWORK";
  else if (player.mode === "flying" && stationDistance < 58) promptText = "[ E ]  DOCK AT WAYFARER EXCHANGE";
  else if (player.mode === "flying" && altitude < 18) promptText = "[ E ]  LAND ON VESPER";
  prompt.textContent = promptText;
  prompt.style.opacity = promptText ? "1" : "0";
}

// -----------------------------------------------------------------------------
// Start and main loop
// -----------------------------------------------------------------------------

objectiveText.textContent = journal;
startButton.addEventListener("click", () => {
  started = true;
  intro.style.opacity = "0";
  setTimeout(() => intro.classList.add("hidden"), 850);
  renderer.domElement.requestPointerLock();
});

function animate(now) {
  requestAnimationFrame(animate);
  const dt = Math.min((now - lastTime) / 1000, 0.04);
  lastTime = now;

  if (started) {
    if (player.mode === "walking") updateWalking(dt);
    else updateFlight(dt);

    planet.rotation.y += homeData.rotation;
    moon.rotation.y += 0.0003;
    station.rotation.y += 0.00012;
    starfield.rotation.y += 0.000002;
    updateHUD();
  } else {
    camera.position.set(0, 30, 230);
    camera.lookAt(0, 0, 0);
    planet.rotation.y += 0.00008;
    station.rotation.y += 0.00008;
  }

  renderer.render(scene, camera);
}

window.addEventListener("resize", () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});

animate(performance.now());

// Expose a small, deliberate debugging surface for development tools.
window.infiniteFrontier = {
  universe,
  system,
  player,
  shipState,
  get journal() { return journal; },
  setObjective
};
