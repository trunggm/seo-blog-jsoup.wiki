##Ham lay noi dung va chinh sua luon bai viet trc khi post


```
//Js function must return array of string link
function beforePost(document){
    var data = new Array();
    var title = document.select('div.article__body h1').text();
    data['title'] = title;
    //log(title);

    // lay small title cua bai viet
    var smallTitle = '\t'+document.select('div.article__text p:nth-child(1)').text();
    //log(smallTitle);
    
    // de anh mac dinh cua bai viet
    var imgHeader = document.select('div.article__text p:nth-child(2) img');
    var src ='https://smhttp-nex.nexcesscdn.net/803313/static/images/blog/2016-02/button.jpg'
    if(imgHeader.size()>0){
        // neu bai viet co anh thi thay no bang anh cua bai viet 
        src = imgHeader.attr('src');
    }

    var content = document.select('div.article__text');
    // unwrap cac link trong bai viet 
    content.select('a').unwrap();
    // xoa bo cac thanh phan ko can thiet
    content.select('p:nth-child(1)').remove();
    content.select('p:nth-child(1)').remove();
    
    // sau khi xoa bo cac thanh phan khong can thiet
    // chung ta lay noi dung text cua tung the noi dung
    // sau do load va mot noi dung dc dinh nghia san
    
    
    content.prepend('<img src="'+src+'">');
    // them mot tieu de con vao bai viet
    // dung chuan cho small title
    content.prepend('<h2 style="font-weight: 300; font-family: \''+'Open Sans'+'\', sans-serif;">'+smallTitle+'</h2>');

    
    data['content'] = content.html();
    return data;
}
```