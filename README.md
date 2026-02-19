# Index.html
<!DOCTYPE html>
<html>
<head>
<title>Basic GK Quiz</title>
<style>
body {
    font-family: Arial;
    background: #f0f0f0;
    text-align: center;
}
.quiz-box {
    background: white;
    width: 400px;
    margin: 50px auto;
    padding: 20px;
    border-radius: 10px;
}
button {
    width: 80%;
    padding: 10px;
    margin: 5px;
}
</style>
</head>
<body>

<div class="quiz-box">
<h2>Basic GK Quiz</h2>
<p id="question"></p>
<div id="options"></div>
<button onclick="nextQuestion()">Next</button>
<p id="score"></p>
</div>

<script>
let quiz = [
{q:"Capital of India?", o:["Mumbai","Delhi","Chennai","Kolkata"], a:"Delhi"},
{q:"Who is known as Father of Nation?", o:["Nehru","Gandhi","Patel","Ambedkar"], a:"Gandhi"},
{q:"Article 14 relates to?", o:["Equality","Freedom","Education","Religion"], a:"Equality"},
{q:"Largest planet?", o:["Earth","Mars","Jupiter","Venus"], a:"Jupiter"},
{q:"RBI established in?", o:["1935","1947","1950","1920"], a:"1935"},
{q:"Battle of Plassey year?", o:["1757","1764","1857","1707"], a:"1757"},
{q:"Unit of Force?", o:["Newton","Joule","Watt","Pascal"], a:"Newton"},
{q:"Longest river in India?", o:["Ganga","Yamuna","Godavari","Narmada"], a:"Ganga"},
{q:"GST launched in?", o:["2016","2017","2018","2015"], a:"2017"},
{q:"UNO headquarters?", o:["Paris","New York","London","Geneva"], a:"New York"}
];

let index = 0;
let score = 0;
let selected = "";

function loadQuestion(){
    document.getElementById("question").innerText = quiz[index].q;
    let optionsHtml = "";
    quiz[index].o.forEach(opt=>{
        optionsHtml += `<button onclick="selectOption('${opt}')">${opt}</button><br>`;
    });
    document.getElementById("options").innerHTML = optionsHtml;
}

function selectOption(opt){
    selected = opt;
}

function nextQuestion(){
    if(selected === quiz[index].a){
        score++;
    }
    selected = "";
    index++;

    if(index < quiz.length){
        loadQuestion();
    } else {
        document.querySelector(".quiz-box").innerHTML =
        "<h2>Your Score: "+score+"/"+quiz.length+"</h2>";
    }
}

loadQuestion();
</script>

</body>
</html>
