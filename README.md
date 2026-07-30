*{
    box-sizing:border-box;
}

body{
    margin:0;
    font-family:Arial, Helvetica, sans-serif;
    background:linear-gradient(135deg,#dbeafe,#fef3c7);
    text-align:center;
    color:#1f2937;
}

header{
    background:#2563eb;
    color:white;
    padding:25px;
}

h1{
    margin:0;
}

.menu{
    margin:20px;
}

button{
    background:#1d4ed8;
    color:white;
    border:none;
    padding:15px 25px;
    margin:10px;
    border-radius:12px;
    cursor:pointer;
    font-size:16px;
    transition:.3s;
}

button:hover{
    background:#1e40af;
    transform:scale(1.05);
}

.jogo{
    background:white;
    width:90%;
    max-width:900px;
    margin:20px auto;
    padding:25px;
    border-radius:20px;
    box-shadow:0 5px 20px #999;
}

.escondido{
    display:none;
}


.grid{
    display:grid;
    grid-template-columns:repeat(10,40px);
    justify-content:center;
    gap:4px;
    margin:20px;
}


.grid.dificil{
    grid-template-columns:repeat(20,32px);
}



.letra{

    width:40px;
    height:40px;

    display:flex;
    align-items:center;
    justify-content:center;

    background:#e0f2fe;

    border-radius:6px;

    font-weight:bold;

    cursor:pointer;

    user-select:none;

}


.dificil .letra{

    width:32px;
    height:32px;

    font-size:13px;

}



.letra:hover{

    background:#93c5fd;

}


.selecionada{

    background:#facc15 !important;

}


.encontrada{

    background:#22c55e !important;

    color:white;

}



footer{

    margin:30px;

    font-weight:bold;

}



@media(max-width:600px){

.grid{

    grid-template-columns:repeat(10,30px);

}


.letra{

    width:30px;
    height:30px;

    font-size:12px;

}


.grid.dificil{

    grid-template-columns:repeat(10,30px);

}

}
