# ECE425_FinalProj_F26
Repository containing all files for the Music Box final project for ECE 425, Fall 2026 CSUN

This project uses the Texas Instruments Tiva C Series TM4C123GH6PM microcontroller to ...

The interactive music box plays a melody while coordinating a light show on the EduBase LEDs in time with the song. The user can start, pause playback, choose a song, and adjust the tempo using the board's buttons. As each note plays, the LEDs will change color or pattern to match the melody's rhythm. 

The program stores each song as a sequence of notes and durations. The timer module coordinates the notes and LED changes, while a PWM output generates the tones throuhg a buzzer or speaker.
