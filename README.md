# Pruebas

<details>
<summary>????</summary>
**ME LA SÚPER PELAN TODOS ALV** 
</details>

<details>
<summary>Tarea #982</summary>

# **Crear un gif que explique algún concepto**

<details>
<summary>GIF: ¿Qué es una manzana?</summary>

![¿Qué es una manzana?](manzana.gif)

</details>

</details>

<details>
<summary>Tarea #980</summary>

# **Crear un juego en bash**

Juego de **Adivina el número**: la computadora elige un número al azar y el jugador tiene intentos limitados para adivinarlo. Después de cada intento recibe una pista (más alto / más bajo). Tiene 3 dificultades, sistema de puntos y récord.

<details>
<summary>Código (juego.sh)</summary>

```bash
#!/bin/bash
# Tarea #980 - Juego en bash: Adivina el número

record=0

elegir_dificultad() {
    echo ""
    echo "Elige la dificultad:"
    echo "1) Fácil   (1-50,  10 intentos)"
    echo "2) Normal  (1-100, 7 intentos)"
    echo "3) Difícil (1-500, 9 intentos)"
    read -p "Opción: " dif
    case $dif in
        1) max=50;  intentos=10 ;;
        2) max=100; intentos=7 ;;
        3) max=500; intentos=9 ;;
        *) echo "Opción inválida, se usará Normal."; max=100; intentos=7 ;;
    esac
}

jugar() {
    elegir_dificultad
    secreto=$(( RANDOM % max + 1 ))
    usados=0
    echo ""
    echo "Pensé un número entre 1 y $max. Tienes $intentos intentos."

    while [ $usados -lt $intentos ]; do
        read -p "Intento $((usados + 1))/$intentos: " num

        if ! [[ "$num" =~ ^[0-9]+$ ]]; then
            echo "Escribe solo números."
            continue
        fi

        usados=$((usados + 1))

        if [ "$num" -eq "$secreto" ]; then
            puntos=$(( (intentos - usados + 1) * 10 ))
            echo "¡Ganaste! Lo adivinaste en $usados intentos. Puntos: $puntos"
            if [ $puntos -gt $record ]; then
                record=$puntos
                echo "¡Nuevo récord!"
            fi
            return
        elif [ "$num" -lt "$secreto" ]; then
            echo "Más alto ⬆"
        else
            echo "Más bajo ⬇"
        fi
    done

    echo "Perdiste. El número era $secreto."
}

instrucciones() {
    echo ""
    echo "INSTRUCCIONES"
    echo "- La computadora piensa un número al azar."
    echo "- Tú escribes un número y te dice si el secreto es más alto o más bajo."
    echo "- Entre menos intentos uses, más puntos ganas."
}

while true; do
    echo ""
    echo "===== ADIVINA EL NÚMERO ====="
    echo "1) Jugar"
    echo "2) Ver récord"
    echo "3) Instrucciones"
    echo "4) Salir"
    read -p "Elige una opción: " opcion

    case $opcion in
        1) jugar ;;
        2) echo "Récord actual: $record puntos" ;;
        3) instrucciones ;;
        4) echo "¡Gracias por jugar!"; break ;;
        *) echo "Opción inválida." ;;
    esac
done
```

</details>

<details>
<summary>Ejecución</summary>

```bash
chmod +x juego.sh
./juego.sh
```

![alt text](980.png)

</details>
</details>