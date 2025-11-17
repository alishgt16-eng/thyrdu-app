<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Thyrdu 3D Cinematic Intro</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    html,body { height:100%; margin:0; background:#07070b; font-family: Arial, sans-serif; }
    #overlay {
      position: absolute; top:20px; left:20px; z-index:10; color:#cfeffd;
      background: rgba(0,0,0,0.35); padding:10px 14px; border-radius:8px; font-size:14px;
      backdrop-filter: blur(4px);
    }
    #cta {
      position: absolute; right:20px; bottom:20px; z-index:10;
    }
    .btn {
      background: linear-gradient(90deg,#00f0ff,#b800ff); color:white; padding:10px 16px; border-radius:8px;
      border: none; cursor:pointer; font-weight:600;
    }
    canvas { display:block; }
  </style>
</head>
<body>
  <div id="overlay">Thyrdu Intro — Click any icon to visit that section</div>
  <div id="cta"><button class="btn" onclick="openLanding()">Open Landing</button></div>

  <!-- Three.js + extras via CDN -->
  <script src="https://cdn.jsdelivr.net/npm/three@0.162.0/build/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.162.0/examples/js/controls/OrbitControls.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.162.0/examples/js/loaders/FontLoader.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.162.0/examples/js/geometries/TextGeometry.js"></script>

  <script>
  // ---------- Scene Setup ----------
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(60, window.innerWidth/window.innerHeight, 0.1, 1000);
  camera.position.set(0, 10, 30);

  const renderer = new THREE.WebGLRenderer({antialias:true, alpha:false});
  renderer.setPixelRatio(window.devicePixelRatio || 1);
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.body.appendChild(renderer.domElement);

  // Resize handler
  window.addEventListener('resize', ()=>{
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  });

  // ---------- Lights ----------
  const ambient = new THREE.AmbientLight(0x404050, 1.2);
  scene.add(ambient);
  const point = new THREE.PointLight(0xffffff, 1.8);
  point.position.set(50,50,50);
  scene.add(point);

  // ---------- Particles ----------
  const pCount = 700;
  const pGeo = new THREE.BufferGeometry();
  const pPos = new Float32Array(pCount * 3);
  for(let i=0;i<pCount*3;i++){
    pPos[i] = (Math.random()-0.5) * 120;
  }
  pGeo.setAttribute('position', new THREE.BufferAttribute(pPos, 3));
  const pMat = new THREE.PointsMaterial({ color: 0x66f0ff, size: 0.6, opacity: 0.9, transparent: true });
  const particles = new THREE.Points(pGeo, pMat);
  scene.add(particles);

  // ---------- Ground subtle plane (for depth) ----------
  const planeGeo = new THREE.PlaneGeometry(400,400);
  const planeMat = new THREE.MeshStandardMaterial({ color:0x060616, metalness:0.2, roughness:0.9 });
  const plane = new THREE.Mesh(planeGeo, planeMat);
  plane.rotation.x = -Math.PI/2;
  plane.position.y = -30;
  plane.receiveShadow = true;
  scene.add(plane);

  // ---------- Orbit controls (demo; remove for pure cinematic) ----------
  const controls = new THREE.OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;
  controls.dampingFactor = 0.08;
  controls.enablePan = false;
  controls.minDistance = 10;
  controls.maxDistance = 80;
  controls.autoRotate = false;

  // ---------- Load 3D Text (Thyrdu) ----------
  let mainTextMesh = null;
  const fontLoader = new THREE.FontLoader();
  fontLoader.load('https://threejs.org/examples/fonts/helvetiker_bold.typeface.json', function(font){
    const tg = new THREE.TextGeometry('Thyrdu', {
      font: font,
      size: 5.2,
      height: 1.3,
      curveSegments: 12,
      bevelEnabled: true,
      bevelThickness: 0.28,
      bevelSize: 0.18,
      bevelSegments: 5
    });
    tg.center();

    const mat = new THREE.MeshStandardMaterial({
      color: 0x00f0ff,
      metalness: 0.85,
      roughness: 0.15,
      emissive: 0x003f3f,
      emissiveIntensity: 0.8
    });

    mainTextMesh = new THREE.Mesh(tg, mat);
    scene.add(mainTextMesh);
  });

  // ---------- Features (spheres + labels) ----------
  const features = [
    { name:'Social', route:'/social', color:0xff4d4d, pos:[-16,6,0] },
    { name:'Blogs', route:'/blogs', color:0x4dff88, pos:[16,6,0] },
    { name:'Marketplace', route:'/marketplace', color:0x4da6ff, pos:[-16,-6,0] },
    { name:'Gaming', route:'/gaming', color:0xffd24d, pos:[16,-6,0] },
    { name:'Jobs', route:'/jobs', color:0xff4dd2, pos:[0,-12,0] },
    { name:'Crypto', route:'/wallet', color:0x4dfff0, pos:[0,12,0] }
  ];

  const featureMeshes = [];
  const labelSprites = [];

  function createLabel(text, color=0xffffff) {
    // simple canvas sprite label
    const canvas = document.createElement('canvas');
    canvas.width = 512; canvas.height = 128;
    const ctx = canvas.getContext('2d');
    ctx.fillStyle = 'rgba(0,0,0,0)';
    ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.font = 'bold 42px Arial';
    ctx.fillStyle = '#' + color.toString(16).padStart(6,'0');
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(text, canvas.width/2, canvas.height/2);
    const tex = new THREE.CanvasTexture(canvas);
    tex.needsUpdate = true;
    const mat = new THREE.SpriteMaterial({ map: tex, transparent: true, depthWrite: false });
    const sprite = new THREE.Sprite(mat);
    sprite.scale.set(6,1.5,1);
    return sprite;
  }

  features.forEach((f, idx)=>{
    const geom = new THREE.SphereGeometry(1.4, 32, 32);
    const mat = new THREE.MeshStandardMaterial({ color: f.color, emissive: f.color, emissiveIntensity: 0.35, metalness:0.6, roughness:0.25 });
    const mesh = new THREE.Mesh(geom, mat);
    mesh.position.set(...f.pos);
    mesh.userData = { route: f.route, name: f.name, idx };
    scene.add(mesh);
    featureMeshes.push(mesh);

    // Add label sprite
    const label = createLabel(f.name, f.color);
    label.position.set(f.pos[0], f.pos[1]+2.6, f.pos[2]);
    scene.add(label);
    labelSprites.push(label);
  });

  // ---------- Raycaster for clicks ----------
  const raycaster = new THREE.Raycaster();
  const pointer = new THREE.Vector2();

  function onPointerDown(e) {
    // calculate pointer in normalized device coordinates
    const rect = renderer.domElement.getBoundingClientRect();
    pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
    pointer.y = - ((e.clientY - rect.top) / rect.height) * 2 + 1;
    raycaster.setFromCamera(pointer, camera);
    const intersects = raycaster.intersectObjects(featureMeshes, false);
    if(intersects.length > 0) {
      const mesh = intersects[0].object;
      const route = mesh.userData.route || '/';
      // visual feedback
      mesh.scale.set(1.6,1.6,1.6);
      setTimeout(()=>{ mesh.scale.set(1.0,1.0,1.0); }, 350);
      // navigate (placeholder) - change to your actual route
      console.log('Navigate to:', route);
      // If you embed in Sngine, replace below with actual route, e.g. window.location.href = route;
      window.open(route, '_blank');
    }
  }
  renderer.domElement.addEventListener('pointerdown', onPointerDown);

  // ---------- CTA handler ----------
  function openLanding() {
    window.open('/', '_blank'); // change to your landing/APP url
  }
  window.openLanding = openLanding;

  // ---------- Animation loop ----------
  let t = 0;
  function animate() {
    requestAnimationFrame(animate);
    t += 0.01;

    // rotate main text gently
    if(mainTextMesh) {
      mainTextMesh.rotation.y += 0.008;
      mainTextMesh.rotation.x = Math.sin(t*0.1) * 0.03;
    }

    // orbit feature spheres in dynamic pattern
    featureMeshes.forEach((m, i) => {
      const base = features[i].pos;
      const speed = 0.35 + i*0.03;
      const radiusX = 12 + (i%2)*6;
      const radiusZ = 8 + (i%3)*4;
      m.position.x = base[0] + Math.cos(t*speed + i) * radiusX;
      m.position.z = base[2] + Math.sin(t*speed + i) * radiusZ;
      m.position.y = base[1] + Math.sin(t*speed*0.8 + i) * 2.2;
      m.rotation.y += 0.015 + i*0.001;
      // update label positions to follow
      labelSprites[i].position.set(m.position.x, m.position.y + 2.6, m.position.z);
    });

    // subtle particles rotate
    particles.rotation.y += 0.0008;

    controls.update();
    renderer.render(scene, camera);
  }
  animate();

  </script>
</body>
</html>
