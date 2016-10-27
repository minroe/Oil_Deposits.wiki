Welcome to the Oil_Deposits wiki!

Code:

String [] positionlist;
PImage mapImage;
Oil[] myoil;


int y = 325;
int x = 0;
int w = 0;
int speed = 1;
void setup(){
  size(2000, 2000);
  positionlist = loadStrings("positions.txt");
  frameRate(12);
  mapImage = loadImage("Winkel_triple_projection_SW (1).jpg");
  //noLoop();

  
  
   
  
}

void draw() {
  image(mapImage, 0, 0);
  
  mouseOver();
  
  
  for(int i=0; i<positionlist.length; i++){
  String [] positionItems = split(positionlist[i], "\t");
    int w = int(positionItems [1]);
    w-= speed;
    if(w<=0){
      w= int(positionItems[1]);
    }
    
    if(keyPressed == true){
      fill(255);
      textSize(50);
      text(positionItems[0], int(positionItems[2] + 50), int(positionItems[3] + 50));
    }else{
      text(0,0,0);
    }
    fill(255);
    textSize(25);
    text("Red - Nearly depleted", 1500, 850);
    text("Yellow - Reached half-life", 1500, 900);
    text("Green - Oil reserves are abundant", 1500, 950);
    textSize(35);
    text("still being drilled",1500,800);
    text("And depletion rates of those",1500,750);
    textSize(50);
    text("Largest Oil Wells",1500,700);
  }
  
  
  DataFunction();
  ClickFunction();
  
}


  
  
  
 void DataFunction(){ 
 // noLoop();
  for(int i=0; i<positionlist.length; i++) {
    String [] positionItems = split(positionlist[i], "\t");
    
    //Color Mapping their time left to until dry
    fill(int(positionItems[4]), int(positionItems[5]), int(positionItems[6]));
   
    //Creating The Map Key
    textSize(50); 
    //text(positionItems[0], 150, y);
    text(positionItems[0], 150, int(positionItems[8]));
    
    //Adds to key to help you find them based on their size
    rect(350, int(positionItems[8])-50, int(positionItems[1]), 50); 
    
    //Creating the Oil Wells on the Map
    ellipse(int(positionItems[2]),int(positionItems[3]),int(positionItems[1]),int(positionItems[1]));
   
   
    
    
    
    if(y>2000){
      y = 325;
    }else{
      y+=50;
    }
    
  }
  
    
}

void ClickFunction(){
  for(int i=0; i<positionlist.length; i++) { //incrimintation at the end of the if statment.
   String [] positionItems = split(positionlist[i], "\t");
    
    if(keyPressed == true){
      strokeWeight(2);
      line(400, int(positionItems[8]), int(positionItems[2]), int(positionItems[3]));
 
      
    }else{
      line(0,0,0,0);
    }
    
  }
}
   
    void mouseOver(){ 
      
      //String of (if else) statements for practice, could be done using string data but I did that earlier, trying something new);
      // These statements deal with the respective mouse overs for each part of the key;
      // displays in text the annual percent of decline;
      
      if (mouseX > 350 && mouseX < 350 + 83 && mouseY > 275 && mouseY < 275 + 50){
      fill(255);
      textSize(40);
      text("Eight Percent Decline", mouseX + 50, mouseY + 50);
    
    }else
    
      if (mouseX > 350 && mouseX < 350 + 72 && mouseY > 325 && mouseY < 325 + 50){
      fill(255);
      textSize(40);
      text("Sixteen Percent Decline", mouseX + 50, mouseY + 50);
    
    }else
    
      if (mouseX > 350 && mouseX < 350 + 66 && mouseY > 375 && mouseY < 375 + 50){
      fill(255);
      textSize(40);
      text("Ten Percent Decline", mouseX + 50, mouseY + 50);
    
    }else
    
      if (mouseX > 350 && mouseX < 350 + 37 && mouseY > 425 && mouseY < 425 + 50){
      fill(255);
      textSize(40);
      text("Two Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
      
      if (mouseX > 350 && mouseX < 350 + 40 && mouseY > 475 && mouseY < 475 + 50){
      fill(255);
      textSize(40);
      text("Two and a Half Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
      
      if (mouseX > 350 && mouseX < 350 + 35 && mouseY > 525 && mouseY < 525 + 50){
      fill(255);
      textSize(40);
      text("Six Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
    
      if (mouseX > 350 && mouseX < 350 + 30 && mouseY > 575 && mouseY < 575 + 50){
      fill(255);
      textSize(40);
      text("Eight Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
    
      if (mouseX > 350 && mouseX < 350 + 28 && mouseY > 625 && mouseY < 625 + 50){
      fill(255);
      textSize(40);
      text("Eleven Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
    
      if (mouseX > 350 && mouseX < 350 + 26 && mouseY > 675 && mouseY < 675 + 50){
      fill(255);
      textSize(40);
      text("Eleven Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
      
      if (mouseX > 350 && mouseX < 350 + 8 && mouseY > 725 && mouseY < 725 + 50){
      fill(255);
      textSize(40);
      text("Seven Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
      
      if (mouseX > 350 && mouseX < 350 + 30 && mouseY > 775 && mouseY < 775 + 50){
      fill(255);
      textSize(40);
      text("Four Percent Decline", mouseX + 50, mouseY + 50);
      
    }else
      
      if (mouseX > 350 && mouseX < 350 + 17 && mouseY > 825 && mouseY < 825 + 50){
        fill(255);
        textSize(40);
        text("Five Percent Decline", mouseX + 50, mouseY + 50);
      }else{
        text(0,0,0);
      }
    

        
        
        
        
      
      
      
      
        
      //if (
    //}else{
    //text(0,0);
    //}
    //if (mouseX > x && mouseX < x + 200 && mouseY > y && mouseY < y + 50)
    //text(
    //}else{
    //text(


}

 
    
