# Blog SEO soup
## 1. Ham lay noi dung bai viet
* mot ham lay noi dung bai viet co dau vao la mot document html
* Tra ve la mot mang data gom 2 thanh phan la title cua bai viet
* va mot phan la noi dung cua bai viet
* duoi day la mot ham cu the de lay noi dung bai viet

mot ham co ban de lay noi dung bai post:

```
//Js function must return array of string link
function beforePost(document)
{
    var data = new Array();
    var title = document.select('#title').text();
    data['title'] = title;

    // lay small title cua bai viet
    var smallTitleSelector = document.select('#dek');
    var smallTitle = title;
    if(smallTitleSelector.size()>0){
        smallTitle = smallTitleSelector.text();
    }
     
    // lua chon co lay anh mac dinh cua bai viet va small title hay ko mac dinh la true
    var smallTitleOption = true;
    var imgHeaderOption = true;

    // de anh mac dinh cua bai viet
    // chung ta lay anh cover cua bai viet, co the co nhieu img trung selector vi vay chung ta se chuyen no
    // thanh mot array sau do moi xu ly
    var imgHeaderArray = document.select('img#hero-img').toArray();

    // neu ko co image cover thi chung ta se su dung mot image mac dinh cho bai viet
    // srcHeader = 'https://smhttp-nex.nexcesscdn.net/803313/static/images/blog/2016-02/button.jpg'
    // nen chon tu 8 den 10 img mac dinh sau do chon random
    var srcHeader = 'img mac dinh is here';
    if(imgHeaderArray.length>0){
        // neu bai viet co anh thi thay no bang anh cua bai viet 
        srcHeader = imgHeaderArray[0].attr('src');
    }

    // tiep thep chung ta chon phan contentWeb chinh cua web:
    var contentWeb = document.select('#primary > div.article-body--text');
    // xu ly cac thanh phan ko can thiet:
    contentWeb.select('div').remove();
    contentWeb.select('aside').remove();
    // loai bo cac the a
    contentWeb.select('a').unwrap();

    // de cac bai viet co cung mot form chung ta can lay tat ca cac doan text content
    // xu ly cac doan text va cho chung vao cac the da co san css
    // xu ly san o day:


    // tao mot the trong de chua content bai viet
    document.append('<div id="content-post"></div>')
    var content = document.select('#content-post');

    // them cover anh vs source srcHearder tu trc vao bai viet, co the kem them css
    if(imgHeaderOption)
        content.prepend('<img src="'+srcHeader+'" style="width: inherit!important; height: auto!important;">');
    // them sumary smallTitle da lay o tren vao dau bai viet 
    if(smallTitleOption)
        content.prepend('<h2 style="font-weight: 300; font-family: \''+'Open Sans'+'\', sans-serif;">'+smallTitle+'</h2>');
    // chen noi dung vao cuoi bai
    content.append(contentWeb);
    data['content'] = content.html();
    return data;
}
```


### chu y chung ta co the dat nhieu anh mac dinh roi chon random  trong so chung khi chung ta can:
```
 // nen chon tu 8 den 10 img mac dinh sau do chon random
    var imgDefault = [
            'http://www.rapidvaluesolutions.com/wp-content/uploads/2013/03/mobility-integration.gif',
            'https://vceplus.com/wp-content/uploads/2015/04/Best-Enterprise-Mobility.jpg',
            'http://corporate.ford.com/microsites/sustainability-report-2013-14/images/content/sr13_mobility_bg_large.gif',
            'http://creintech.com/img/enpmob.jpg',
            'http://54.174.189.58/wp-content/uploads/2015/03/36423497-1024x833.jpeg',
            'http://www.informationsecuritybuzz.com/wp-content/uploads/Enterprise-Mobility_5.jpg',
            'http://www.pbotech.com/wp-content/uploads/2015/07/mobility-038295c5.png',
            'https://www.perceptive-solutions.com/wp-content/uploads/2014/06/mobility.jpg',
            'http://files.itproportal.com/wp-content/uploads/2015/01/Mobile-device-management-900x506.jpg',
            'http://previews.123rf.com/images/agencyby/agencyby1305/agencyby130500018/19413167-Business-people-discussing-graphs-on-the-laptop-sitting-at-the-table-Close-up-of-hands-and-laptop-Stock-Photo.jpg',
            'http://www.dqindia.com/wp-content/uploads/2015/04/mobility.jpg'];
    var randomIndex = Math.floor(Math.random()*imgDefault.length);
    var srcHeader = imgDefault[randomIndex];
    if(imgHeaderArray.length>0){
        // neu bai viet co anh thi thay no bang anh cua bai viet 
        srcHeader = imgHeaderArray[0].attr('src');
    }
```


Sau khi lay dc noi dung anh, chung ta can xu ly anh theo noi dung
```
// xu ly anh
    // append mot the anh phia sau mot the co chua anh goc
    var imgArray = contentWeb.select("table").toArray();
    //log(imgArray.length);
    if(imgArray.length>0){
        for(var i=0; i<imgArray.length; i++){
            var img  = imgArray[i].select('img');
            var imgSrc = img.attr('src');
            imgArray[i].after('<img src="'+imgSrc+'" style="width: inherit!important; height: auto!important;">');
        }
    }
```