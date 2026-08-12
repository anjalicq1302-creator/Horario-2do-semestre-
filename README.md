<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Horario 2026-B - Arquitectura UNSA</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #0d1117; color: #c9d1d9; padding: 20px; }
        .container { max-width: 900px; margin: auto; background: #161b22; padding: 20px; border-radius: 8px; border: 1px solid #30363d; }
        h2 { text-align: center; color: #58a6ff; }
        .curso-box { background: #21262d; padding: 15px; margin-bottom: 15px; border-radius: 6px; border: 1px solid #30363d; }
        .curso-box h3 { margin-top: 0; color: #7ee787; }
        label { display: block; margin: 5px 0; cursor: pointer; }
        button { background: #238636; color: white; border: none; padding: 10px 20px; font-size: 16px; border-radius: 6px; cursor: pointer; width: 100%; margin-top: 20px; }
        button:hover { background: #2ea043; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #30363d; padding: 8px; text-align: center; font-size: 14px; }
        th { background: #1f6feb; color: white; }
    </style>
</head>
<body>

<div class="container">
    <h2>Configura tu Horario 2026-B (Semestre 2)</h2>
    
    <div id="configuracion">
        <!-- Taller de Diseño Arquitectónico 2 -->
        <div class="curso-box">
            <h3>Taller de Diseño Arquitectónico 2</h3>
            <label><input type="radio" name="taller" value="A" data-horario="Lunes, Miércoles, Jueves 07:10 - 14:00"> Turno A: Lunes, Miércoles, Jueves (07:10 - 14:00)</label>
            <label><input type="radio" name="taller" value="B" data-horario="Lunes, Miércoles, Jueves 14:00 - 21:00"> Turno B: Lunes, Miércoles, Jueves (14:00 - 21:00)</label>
        </div>

        <!-- Realidad Nacional -->
        <div class="curso-box">
            <h3>Realidad Nacional</h3>
            <label><input type="radio" name="realidad" value="A" data-horario="Martes 07:10 - 11:30"> Turno A: Martes (07:10 - 11:30)</label>
            <label><input type="radio" name="realidad" value="B" data-horario="Martes 14:00 - 18:30"> Turno B: Martes (14:00 - 18:30)</label>
        </div>

        <!-- Teoría e Historia de la Arquitectura 1 -->
        <div class="curso-box">
            <h3>Teoría e Historia de la Arquitectura 1</h3>
            <label><input type="radio" name="teoria" value="A" data-horario="Martes 09:40 - 14:00"> Turno A: Martes (09:40 - 14:00)</label>
            <label><input type="radio" name="teoria" value="B" data-horario="Martes 15:50 - 20:10"> Turno B: Martes (15:50 - 20:10)</label>
        </div>

        <!-- Representación Arquitectónica 2 -->
        <div class="curso-box">
            <h3>Representación Arquitectónica 2</h3>
            <label><input type="radio" name="representacion" value="A" data-horario="Miércoles 09:40 - 14:00"> Turno A: Miércoles (09:40 - 14:00)</label>
            <label><input type="radio" name="representacion" value="B" data-horario="Miércoles 14:00 - 18:30"> Turno B: Miércoles (14:00 - 18:30)</label>
        </div>

        <!-- Lingüística, Comprensión y Redacción Académica -->
        <div class="curso-box">
            <h3>Lingüística, Comprensión y Redacción Académica</h3>
            <label><input type="radio" name="linguistica" value="A" data-horario="Miércoles y Viernes 07:10 - 09:40"> Turno A: Miércoles y Viernes (07:10 - 09:40)</label>
            <label><input type="radio" name="linguistica" value="B" data-horario="Miércoles y Viernes 14:00 - 16:40"> Turno B: Miércoles y Viernes (14:00 - 16:40)</label>
        </div>

        <!-- Geometría Descriptiva -->
        <div class="curso-box">
            <h3>Geometría Descriptiva</h3>
            <label><input type="radio" name="geometria" value="A" data-horario="Viernes 09:40 - 14:00"> Turno A: Viernes (09:40 - 14:00)</label>
            <label><input type="radio" name="geometria" value="B" data-horario="Viernes 14:00 - 19:20"> Turno B: Viernes (14:00 - 19:20)</label>
        </div>

        <!-- Tutoría -->
        <div class="curso-box">
            <h3>Tutoría</h3>
            <label><input type="radio" name="tutoria" value="A" data-horario="Jueves 07:10 - 09:40"> Turno A: Jueves (07:10 - 09:40)</label>
            <label><input type="radio" name="tutoria" value="B" data-horario="Jueves 14:00 - 16:40"> Turno B: Jueves (14:00 - 16:40)</label>
        </div>

        <button onclick="generarHorario()">Generar Mi Horario 2026</button>
    </div>

    <div id="resultado" style="display:none;">
        <h2>Tu Horario Consolidado</h2>
        <table id="tabla-horario">
            <tr>
                <th>Curso</th>
                <th>Turno Elegido</th>
                <th>Horario Exacto</th>
            </tr>
        </table>
        <button onclick="reiniciar()" style="background: #da3633;">Elegir de nuevo</button>
    </div>
</div>

<script>
function generarHorario() {
    const selecciones = [
        { nombre: "Taller de Diseño Arquitectónico 2", input: document.querySelector('input[name="taller"]:checked') },
        { nombre: "Realidad Nacional", input: document.querySelector('input[name="realidad"]:checked') },
        { nombre: "Teoría e Historia de la Arquitectura 1", input: document.querySelector('input[name="teoria"]:checked') },
        { nombre: "Representación Arquitectónica 2", input: document.querySelector('input[name="representacion"]:checked') },
        { nombre: "Lingüística, Comprensión y Redacción Académica", input: document.querySelector('input[name="linguistica"]:checked') },
        { nombre: "Geometría Descriptiva", input: document.querySelector('input[name="geometria"]:checked') },
        { nombre: "Tutoría", input: document.querySelector('input[name="tutoria"]:checked') }
    ];

    for (let item of selecciones) {
        if (!item.input) {
            alert("Por favor selecciona una opción para todos los cursos antes de generar tu horario.");
            return;
        }
    }

    const tabla = document.getElementById('tabla-horario');
    // Limpiar filas anteriores excepto la cabecera
    while (tabla.rows.length > 1) {
        tabla.deleteRow(1);
    }

    selecciones.forEach(item => {
        const fila = tabla.insertRow();
        const celdaCurso = fila.insertCell(0);
        const celdaTurno = fila.insertCell(1);
        const celdaHorario = fila.insertCell(2);

        celdaCurso.innerText = item.nombre;
        celdaTurno.innerText = "Grupo " + item.input.value;
        celdaHorario.innerText = item.input.getAttribute('data-horario');
    });

    document.getElementById('configuracion').style.display = 'none';
    document.getElementById('resultado').style.display = 'block';
}

function reiniciar() {
    document.getElementById('configuracion').style.display = 'block';
    document.getElementById('resultado').style.display = 'none';
}
</script>

</body>
</html>
