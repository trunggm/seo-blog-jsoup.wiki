##  ham lay anh cua page
```
    // de anh mac dinh cua bai viet
    var imgHeader = document.select('article figure img');
    var src ='https://smhttp-nex.nexcesscdn.net/803313/static/images/blog/2016-02/button.jpg'//anh mac dinh cua post chung
    if(imgHeader.size()>0){
        // neu bai viet co anh thi thay no bang anh cua bai viet 
        src = imgHeader.attr('src');
    }
```
