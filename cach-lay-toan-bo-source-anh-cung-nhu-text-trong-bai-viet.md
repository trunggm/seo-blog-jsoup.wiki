## duoi day la cac lay toan bo soure anh trong bai viet
```
    // lay tat ca cac the a tu selector va chuyen no thanh mot mang de xu ly
    // chon mot selector co the tro den tat ca cac anh cua bai viet
    var imgarray = document.select('div.content_story_pages_image img').toArray();
    var srcarray = []
    for( var i =0; i<imgarray.length; i++){
        scrarray.append(imgarray[i].attr['src']);
    }
    // ben trong mang scraarray se chua toan bo source anh cua bai viet the thu tu tu tren xuong duoi
    var srcHeader = 'https://smhttp-nex.nexcesscdn.net/803313/static/images/blog/2016-02/button.jpg';
    if(imgarray.length>0){
        srcHeader = imgarray[0].attr('src');
    }
```