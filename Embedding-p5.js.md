var fromX, fromY;
var toX, toY;
var step = 2.5;
var click = 0;
var button4;

function preload(){
  soundFormats('mp3');
  song4 = loadSound('assets/0s4.mp3'); 
}

function setup() {
  createCanvas(windowWidth, windowHeight);
  background(0, 20, 80);
  capture = createCapture(VIDEO);
  capture.size(480, 360);
  capture.hide();
  
}

function draw(){
  drawscene4();
}

function drawscene4() {
  
  song4.playMode('UntilDone');
  textAlign(CENTER);
  noStroke();
  button = createButton('Answer');
  button.position(width/2-45, 70);
  button.mousePressed(f4);
  button.size(100,40);
  button.style('color', '#212529');
  button.style("font-family", "Helvetica");
  button.style("font-size", "24px");
  button.style('background-color', '#3f37c9');
  
  
  background(0, 20, 80, 10);
	if (random() > 0.9) {
		stroke(255);
		point(random(width), random(height));
	}
	
  // draw stars
	if (random() > 0.95 && step >= 2.5) {
		fromX = random(width);
		fromY = random(height/2);
		toX = random(fromX+10, width);
		toY = random(fromY+10, height/2);
		step = 0;
	}
	
  // draw shooting stars
	if (step < 2.5) {
    // fade background
		let nextStep = step + 0.02;
		strokeWeight(5);
		stroke(0, 20, 80, 30);
		line(fromX, fromY, toX, toY);
		strokeWeight(5);
    // draw star
		if (step < 1) {
			stroke(255, (1-step) * 200);
			line(lerp(fromX, toX, step), lerp(fromY, toY, step),
			  lerp(fromX, toX, nextStep), lerp(fromY, toY, nextStep));
		}
		step = nextStep;
	}
		
	// draw ground
	noStroke();
	fill(0, 10, 20);
	rect(0, height*0.6, width, height);
	
  // draw lake
	noStroke();
	fill(0, 20, 60);
	ellipse(0, height, width*2.5, height*0.75);

  if (click){
  push();
  for (i=0; i<10; i++) {
    strokeWeight(i*15);
    stroke(255, 215, 0, 255-i*25);
    ellipse(width/2, height/2, frameCount%120 + i*60);
    ellipse(width/2, height/2, frameCount%120 + i*50);
    ellipse(width/2, height/2, frameCount%120 + i*40);
    ellipse(width/2, height/2, frameCount%120 + i*30);
  }
  noStroke();
  pop();
  image(capture, width/2-capture.width/2, height/2-capture.height/2, capture.width, capture.height);
  }


 fill(52);
 textSize(50);
 textFont('Helvetica');
 textAlign(CENTER);
 text("What's the most timeless attraction on earth?", width/2, 60);
 
}

function f4() {
  if (song.isPlaying()) {
    click = 0;
    song4.stop();
  } else {
    song4.play();
    click = 1;
  }
}