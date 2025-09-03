let  nextButton = document.querySelector('.next-btn');
let video = document.querySelector('.hero-video-file');


let movieList = ['hero-1.mp4', 'hero-2.mp4', 'hero-3.mp4', 'hero-4.mp4'];

let index = 0;
nextButton.addEventListener('click', function () {
    
    index += 1;
    if (index >= movieList.length) {
        index = 0;
    }
    video.src = movieList[index];
     
    console.log("Now playing: " + movieList[index]);
    video.play();
   
   
});