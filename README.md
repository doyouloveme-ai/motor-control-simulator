# motor-control-simulator
A simple：motorcontrol simulator usinglanguage.
  
#include <stdio.h>

int main() {
    int motor = 0;

    printf("Motor Control Simulator\n");

    // Start motor
    motor = 1;
    if (motor == 1) {
        printf("Motor is RUNNING!\n");
    }

    // Stop motor
    motor = 0;
    if (motor == 0) {
        printf("Motor is STOPPED!\n");
    }

    return 0;
}

