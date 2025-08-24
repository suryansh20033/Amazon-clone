Creating an Amazon clone using HTML and CSS is a great way to practice front-end web development. While we can't recreate all of Amazon’s complex functionality (like backend services, user authentication, cart systems, payment gateways) using just HTML and CSS, we can create a static front page clone that mimics its layout and design.

HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>amazon</title>
    <link rel="stylesheet" href<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.0/css/all.min.css" integrity="sha512-DxV+EoADOkOygM4IR9yXP8Sb2qwgidEmeqAEmDKIOfPRQZOWbXCzLC6vjbZyy0vPisbH2SyW27+ddLVCN+OMzQ==" crossorigin="anonymous" referrerpolicy="no-referrer" />
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="navbar">
            <div class="nav-logo border">
                <div class="logo"></div>
            </div>
            <div class="nav-address border">
                <p class="add-first">Deliver To</p>
                <div class="add-icon">
                    <i class="fa-solid fa-location-dot"></i>
                    <p class="add-second">India</p>

                    
                </div>
            </div>
            <div class="nav-search">
                <select class="Search-select">
                    <option>All</option>
                </select>
                <input type="text" placeholder="Search Amazon.in"class="search-input">
                <button class="search-btn">
                    <i class="fa-solid fa-magnifying-glass"></i>
                
            </div>
        <
            <div class="nav-singin border">
            <p><span>Hello, Sign in</span></p>
            <p class="nav-second">Account $ list</p>
            
             </div>
              <div class="nav-return border">
            <p><span>Returns</span></p>
            <p class="nav-second">$ Order</p>
            
             </div>
        
        <div class="nav-cart border">
            <i class="fa-solid fa-cart-shopping"></i>
            cart
        </div>
    </div>
    <div class="panel">
        <div class="panel-all">
            <i class=" fa-solid fa-bars "></i>
            All
        </div>
        <div class="panel-ops">
            <p>fresh</p>
            <p>today's news</p>
            <p>Customer service</p>
            <p>Registry</p>
            <p>Gift cards</p>
            <p>sell</p>
        </div>
        <div class="panel-deals">
            shop deals in electronics
        </div>

    </header>
    <div class="hero-section">
        <div class="hero-msg">
            Check each product page for other buying options. Price and other details may vary based on product size and colour.<a>Check here to go to amazon.in </a>
        </div>
    </div>

    <div class="shop-secrtion">
        <div class="box1 box">
            <div class="box-content">
                <h2>Health $ personal care</h2>
            <div class="box-img" style="background-image: url('box2_image.jpg');"></div>
            <p>see more</p>
            </div>
                

        </div>
        <div class="box2 box">
            <div class="box-content">
                <h2>Clothes</h2>
            <div class="box-img" style="background-image: url('box1_image.jpg');"></div>
            <p>see more</p>
            </div></div>
        <div class="box3 box">
            <div class="box-content">
                <h2>Tables $ furniture</h2>
            <div class="box-img" style="background-image: url('box3_image.jpg');"> </div>
            <p>see more</p>
            </div></div>
        <div class="box4 box">
            <div class="box-content">
                <h2>Mobiles</h2>
            <div class="box-img" style="background-image: url('box4_image.jpg');"></div>
            <p>see more</p>
            </div>
        </div>
        <div class="box5 box">
            <div class="box-content">
                <h2>Beauty picks</h2>
            <div class="box-img" style="background-image: url('box5_image.jpg');"></div>
            <p>see more</p>
            </div>
                

        </div>
        <div class="box6 box">
            <div class="box-content">
                <h2>pet care</h2>
            <div class="box-img" style="background-image: url('box6_image.jpg');"></div>
            <p>see more</p>
            </div></div>
        <div class="box7 box">
            <div class="box-content">
                <h2>New arrival in toys </h2>
            <div class="box-img" style="background-image: url('box7_image.jpg');"> </div>
            <p>see more</p>
            </div></div>
        <div class="box8 box">
            <div class="box-content">
                <h2>discover fashion trends</h2>
            <div class="box-img" style="background-image: url('box8_image.jpg');"></div>
            <p>see more</p>
            </div></div>
        
    </div>
    <footer>
        <div class="foot-panel1">back to top</div>
        <div class="foot-panel2">
            <u>
                <p>Get to Know Us</p>
                <a>careers</a>
                <a>about us</a>
                <a>press releases</a>
                <a>amazon science</a>
                <a>investor relations</a>
                <a>amazon devices</a>
            </u>
            <u>
                <p>Get to Know Us</p>
                <a>careers</a>
                <a>about us</a>
                <a>press releases</a>
                <a>amazon science</a>
                <a>investor relations</a>
                <a>amazon devices</a>
            </u>
            <u>
                <p>Get to Know Us</p>
                <a>careers</a>
                <a>about us</a>
                <a>press releases</a>
                <a>amazon science</a>
                <a>investor relations</a>
                <a>amazon devices</a>
            </u>
            <u>
                <p>Get to Know Us</p>
                <a>careers</a>
                <a>about us</a>
                <a>press releases</a>
                <a>amazon science</a>
                <a>investor relations</a>
                <a>amazon devices</a>
            </u>

        </div>
        <div class="foot-panel3">
            <div class="logo"></div>
        </div>
        <div class="foot-panel4">
            <div class="pages">
                <a>Conditions of Use</a>
                <a>Privacy Notice</a>
                <a>Interest-Based Ads</a>

            </div>
            <div class="copyright">
                <p>© 1996-2023, Amazon.com, Inc. or its affiliates</p>
            </div>
        </div>
        
    </footer>
        
</body>
</html>

CSS
*{
    margin: 0;
    font-family: Arial;
    border: border-box;

}
.navbar {
    background-color: #0f1111;
    height: 60px;
    color: white;
    display: flex;
    align-items: center;
    justify-content: space-between;
}
.nav-logo {
    height: 50px;
    width: 100px;
}
.logo{
    background-image: url(amazon_logo\ \(1\).png);
    height: 50px;
    width: 100%;
    background-size: cover;
    
    
}
.border {
    border: 2px solid transparent;
}
.border:hover {
    border: 1.5px solid white;
}
/** box2**/
.add-first {
    color: #cccccc;
    font-size: 1rem;
    margin-left: 15px;
}
.add-second {
    font-size: 1rem;
    margin-left: 3px;
}
.add-icon {
    display: flex;
    align-items: center;
}
/** box3**/
.nav-search {
    display: flex;
    justify-content: space-evenly;
    background-color: pink;
    width: 620px;
    height: 40px;
    border-radius: 4px;
    
}
.Search-select {
    background-color: #f3f3f3;
    width: 50px;
    text-align: center;
    border-top-left-radius: 4px;
    border-bottom-left-radius: 4px;
    border: none;
}
.search-input {
    width: 100%;
    font-size: 1rem;
    border: none;
}
.search-btn{
    width: 45px;
    display: flex;
    justify-content: center;/** horizontal center **/
    align-items: center;/** vertical center **/
    font-size: 1.2rem;
    background-color: #febd69;
    border-top-right-radius: 4px;
    border-bottom-right-radius: 4px;
    
    

}
.nav-search:hover {
    border: 2px solid orange;
}
/** box4**/
span{
    font-size: 0.7rem;
}
.nac-second {
    font-size: 0.85rem;
    font-weight: 700;
}
/** box5**/
 .nav-cart i{
    font-size: 30px;

 }
 .nav-cart {
    font-size: 0.85rem;
    font-weight: 700;
 }
 /** box6**/
 .panel{
    height: 40px;
    background-color: #222f3d;
    display: flex;
    color: white;
    align-items: center;
    justify-content: space-evenly;

 }
 .panel-ops p{
    display: inline;
    margin: 10px;
 }
.panel-ops{
    width: 70%;
    font-size: 0.85rem;
}       
.panel-deals{
    font-size: 0.9rem;
    font-weight: 700;
}  
/**hero-section**/  
.hero-section {
    background-image: url("hero_image.jpg");
    background-size: cover;
    height: 300px; 
    display: flex;
    justify-content: center;
    align-items: flex-end;
}
.hero-msg{
    background-color: white;
    color: black;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.85rem;
    margin-bottom: 25px;
    width: 80%;

}
.hero-msg a{
    color: #007185;

}
/**shop-section**/
.shop-secrtion {
    display: flex;
    flex-wrap: wrap;/** allow items to wrap to the next line **/
    justify-content: space-evenly;
    background-color: #e2e7e6;
}
    
.box{
    /**border: 2px solid black;**/
    height: 400px;
    width: 23%;
    background-color: white;
    padding: 20px 0px 15px;
    margin-top: 15px;
    
}
.box-img {
    height: 300px;
    background-size: cover;
    margin-top: 1rem;
    margin-bottom: 1rem;
}
.box-content {
    margin-left: 1rem;
    margin-right: 1rem;

}
.box-content p{
    color: #007185;
} 
/** footer **/
footer{
    margin-top: 15px;
}
.foot-panel1{
    background-color: #37475a;
    color: white;
    height: 50px; 
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 0.85rem;
    
}  
.foot-panel2{
    background-color: #232f3e;
    color: white;
    height: 300px; 
    display: flex;
    justify-content: space-evenly;
    
    

}
u a{
    display: block;
    font-size: 0.85rem;
    margin-top: 10px;
    color: #dddddd;
}
u a{
    margin-top: 20px;
}
.foot-panel3{
    background-color: #222f3d;
    color: white;
    border-top: 0.5px solid white;
    height: 70px;
    display: flex;
    justify-content: center;
    align-items: center;
    


}
.logo{
    background-image: url("amazon_logo (1).png");
    background-size: cover;
    height: 50px;
    width: 100px; 
    
} .foot-panel4{
    background-color: #0f1111;
    color: white;
    height: 100px;
    display: flex;
    justify-content: center;
    align-items: center;


}
.pages{
    
    padding-top: 25px;
}
.copyright{
    padding-top: 25px;
}
    
    














