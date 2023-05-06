package com.example.myapplication2456;

import android.media.MediaPlayer;
import android.os.Bundle;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        {
            MediaPlayer mediaPlayer = MediaPlayer.create(this,R.raw.powerwolf_in_the_name_of_god);
            mediaPlayer.start();
        }
    }
}