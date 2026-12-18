# Coding
#include "main.h"

#define LED_PORT GPIOC
#define LED_PIN GPIO_PIN_13

void Morse_Signal(char symbol)
{
    HAL_GPIO_WritePin(LED_PORT, LED_PIN, GPIO_PIN_RESET);

    if (symbol == '.')
        HAL_Delay(200);
    else if (symbol == '-')
        HAL_Delay(600);

    HAL_GPIO_WritePin(LED_PORT, LED_PIN, GPIO_PIN_SET);
    HAL_Delay(200);
}

void Morse_Letter(const char *code)
{
    while (*code != '\0')
    {
        Morse_Signal(*code);
        code++;
    }
    HAL_Delay(400);
}

void Morse_Mehrad(void)
{
    Morse_Letter("--");      // M
    Morse_Letter(".");       // E
    Morse_Letter("....");    // H
    Morse_Letter(".-.");     // R
    Morse_Letter(".-");      // A
    Morse_Letter("-..");     // D
}

/* Add inside main(), after MX_GPIO_Init(): */

while (1)
{
    Morse_Mehrad();
    HAL_Delay(1400);
}

/*
Configure PC13 as GPIO_Output, initial HIGH.
*/
