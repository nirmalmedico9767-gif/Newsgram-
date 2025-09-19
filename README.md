package com.example.chatbotapp

import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val chatLayout = findViewById<LinearLayout>(R.id.chatLayout)
        val inputMessage = findViewById<EditText>(R.id.inputMessage)
        val sendButton = findViewById<Button>(R.id.sendButton)
        val chatScroll = findViewById<ScrollView>(R.id.chatScroll)

        fun addMessage(message: String, isUser: Boolean) {
            val textView = TextView(this)
            textView.text = if (isUser) "You: $message" else "Bot: $message"
            textView.textSize = 16f
            textView.setPadding(8, 8, 8, 8)
            chatLayout.addView(textView)
            chatScroll.post { chatScroll.fullScroll(ScrollView.FOCUS_DOWN) }
        }

        sendButton.setOnClickListener {
            val userMessage = inputMessage.text.toString()
            if (userMessage.isNotEmpty()) {
                addMessage(userMessage, true)

                // Simple bot logic (hardcoded replies)
                val botReply = when {
                    userMessage.contains("hi", ignoreCase = true) -> "Hello! I am Newsgram Bot."
                    userMessage.contains("how are you", ignoreCase = true) -> "I am just a bot, but I'm doing fine!"
                    userMessage.contains("bye", ignoreCase = true) -> "Goodbye! Have a nice day!"
                    else -> "Sorry, I don't understand that."
                }

                addMessage(botReply, false)
                inputMessage.text.clear()
            }
        }
    }
}
