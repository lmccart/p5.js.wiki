var scene1 = true;
var scene2 = false;
var scene3 = false;
var scene4 = false;


var NOTELENGTH = 0.2;
var MODFREQ = 10.2; 
var MODAMP = 56.7; 
var DECAYTIME = 0.3;
var SUSTAIN = 0.3;
var y1 = 0;


function preload() {
  fish1 = loadImage('assets/fish1.gif');
  fish2 = loadImage('assets/fish2.gif');
  fish3 = loadImage('assets/fish3.gif');
  fish4 = loadImage('assets/fish4.gif');
  fish5 = loadImage('assets/fish5.gif');
  fish6 = loadImage('assets/fish6.gif');
}

function setup() {
  createCanvas(windowWidth, windowHeight);
  
  // scene1 setup//
  carrier = new p5.Oscillator('saw');
  carrier.freq(year());
  carrier.amp(0);
  carrier.start();
  modulator = new p5.Oscillator('pulse');
  modulator.freq(MODFREQ);
  modulator.amp(MODAMP);
  modulator.start();
  modulator.disconnect();
  carrier.freq(modulator);
  envelope = new p5.Env();
  envelope.setADSR(0.1, DECAYTIME, SUSTAIN, 0.3);
  envelope.setRange(1, 0);
  delay = new  p5.Delay();
  delay.setType('pingPong');
  delay.process(carrier, 0.6, 0.2, year()-MODFREQ * MODAMP);
  reverb = new p5.Reverb();
  reverb.process(carrier, 3, 2);
  filt = new p5.Filter();
  sequence = "Processing Community Day"
    .split('')
    .map(c => c.charCodeAt())
    .map(c => c == 32 ? 0 : c / 2)
  analyzer = new p5.FFT();
  playSequence(sequence);

  fish1.resize(200,150);
  fish2.resize(200,150);
  fish3.resize(250,200);
  fish5.resize(250,200);
  fish6.resize(250,200);
  // scene1 setup//


}

function draw(){
  if(scene1 == true){
  drawscene1();
  } else if(scene2 == true){
    drawscene2();
  } else if(scene3 == true){
    drawscene3();
  } else if(scene4 == true){
    drawscene4();
  }
}








// scene1 part start//
  function drawscene1() {
    push();
    textAlign(CENTER);
    button = createButton('NextScene');
    button.position(0, 0);
    button.mousePressed(f1);
    button.size(150,40);
    button.style('color', '#212529');
    button.style("font-family", "Helvetica");
    button.style("font-size", "28px");
    button.style('background-color', '#1d3557');

    background(93, 165, 255);
    // draw sky
    noStroke();
    fill('#0d1b2a');
    rect(0, 0, width, height*0.5);
    
    fill('#2196f3');
    beginShape();
    var x1 = 0;
    for (let x = 0; x <= width; x += 10) {
      var y = map(noise(x1, y1), 0, 1, height/4, height/2.5);
      vertex(x, y);
      x1 += 0.05;
    }
    y1 += 0.005;
    vertex(width, height/1.2);
    vertex(0, height/1.5);
    endShape();

    for (var x = 0; x <= width; x += 10) {
      var m1 = height*0.7;
      var m2 = height*0.5;
      var m3 = height*0.25;
      var xa1 = width - 1.2*frameCount % width;
      var ya1 = map(noise(x1, y1), 0,1, m1, m1+150);
      var ya2 = map(noise(x1, y1), 0,1, m2, m2+150);
      var ya3 = map(noise(x1, y1), 0,1, m3, m3+150);
      var ya4 = map(noise(x1, y1), 0,1, m1, m1+150);
      var ya5 = map(noise(x1, y1), 0,1, m2, m2+150);
      var ya6 = map(noise(x1, y1), 0,1, m3, m3+150);  

      image(fish1,xa1,ya3);
      image(fish2, xa1+200, ya1);
      image(fish5, xa1-200, ya2);
      image(fish1, xa1-700, ya2);
      image(fish1, xa1-400, ya1);
      image(fish2, xa1+300, ya2);
      image(fish2, xa1+400, ya3);
      image(fish4, width*0.05, height*0.35);
      image(fish3, xa1+450, ya1);
      image(fish3, xa1+780, ya2);
      image(fish6, width*0.5, height*0.35);
      image(fish6, width*0.1, height*0.65);
      image(fish3, xa1+900, ya3);

      moon();

      push();
      fill('#4895ef');
      textSize(50);
      textFont('Helvetica');
      textAlign(CENTER);
      text("Deep and Mysterious Ocean: Timeless Attraction", width/2, 60);
      pop();
    }
    pop();
  }

  function playSequence(seq) {
    sequence.forEach((note, index) => {
      setTimeout(_ => {
        playNote(note);
      },index*NOTELENGTH*1000)});
  }

  function playNote(note) {
    carrier.freq(year() / midiToFreq(note) * MODFREQ);
    playSound(carrier, mouseX, mouseY, NOTELENGTH);
  }

  function mousePressed(event) {
    carrier.freq(year() - mouseY);
    playSound(carrier, mouseX, mouseY, NOTELENGTH);
  }

  function playSound(signal, x, y, noteLength) {
    attack = round(map(x, 0, width, 0, noteLength), 2);
    release = round(noteLength-attack, 2);
    fm = round(map(y, height, 0, 0, MODFREQ), 2);
    delay.delayTime(0.5 / (1+(release/attack)));
    modulator.freq(fm);
    envelope.setADSR(attack, DECAYTIME, SUSTAIN, release);
    envelope.play(signal);
  }

  function moon() {
    push();
    var angle1 = random(0, 2*PI);
    var xpos1 = windowWidth*0.9 + 100 * cos(angle1);
    var ypos1 = windowHeight*0.15 + 100 * sin(angle1);
    var angle2 = random(0, PI);
    var xpos2 = windowWidth*0.9 + 100 * cos(angle2);
    var ypos2 = windowHeight*0.15 + 100 * sin(angle2);
    stroke(255,140,0,15);
    strokeWeight(40);
    line(xpos1, ypos1, xpos2, ypos2);
    pop();
  }
// scene1 part end//









function f1(){
  scene1 = false;
  scene2 = true;
}


function windowResized() {
  resizeCanvas(windowWidth, windowHeight);
}

function keyTyped() {
  if (key === " ") {
    saveCanvas("thumbnail.png");
  }
}