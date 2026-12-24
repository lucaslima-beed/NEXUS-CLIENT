
package com.nexus.client

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

private val Background = Color(0xFF090611)
private val Panel = Color(0xFF191126)
private val Purple = Color(0xFF9B4DFF)
private val White = Color(0xFFF8F5FF)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            NexusClientApp()
        }
    }
}

@Composable
fun NexusClientApp() {
    var performance by remember { mutableStateOf(true) }
    var coordinates by remember { mutableStateOf(true) }
    var armorAlert by remember { mutableStateOf(true) }

    MaterialTheme {
        Column(
            modifier = Modifier
                .fillMaxSize()
                .background(Background)
                .padding(20.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Spacer(modifier = Modifier.height(30.dp))

            Text(
                text = "N",
                color = Purple,
                fontSize = 55.sp,
                fontWeight = FontWeight.ExtraBold
            )

            Text(
                text = "NEXUS CLIENT",
                color = White,
                fontSize = 25.sp,
                fontWeight = FontWeight.Bold
            )

            Text(
                text = "YOUR GAME. YOUR CONTROL.",
                color = Purple,
                fontSize = 11.sp
            )

            Spacer(modifier = Modifier.height(35.dp))

            Text(
                text = "Painel principal",
                color = White,
                fontSize = 22.sp,
                fontWeight = FontWeight.Bold,
                modifier = Modifier.align(Alignment.Start)
            )

            Spacer(modifier = Modifier.height(18.dp))

            FeatureSwitch(
                title = "Modo desempenho",
                description = "Configuração de desempenho",
                checked = performance,
                onChange = { performance = it }
            )

            FeatureSwitch(
                title = "Coordenadas",
                description = "Exibição de coordenadas",
                checked = coordinates,
                onChange = { coordinates = it }
            )

            FeatureSwitch(
                title = "Alerta de armadura",
                description = "Aviso de durabilidade",
                checked = armorAlert,
                onChange = { armorAlert = it }
            )

            Spacer(modifier = Modifier.weight(1f))

            Text(
                text = "NEXUS CLIENT • V0.1.0",
                color = Color.Gray,
                fontSize = 12.sp
            )
        }
    }
}

@Composable
fun FeatureSwitch(
    title: String,
    description: String,
    checked: Boolean,
    onChange: (Boolean) -> Unit
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 7.dp)
            .background(Panel, RoundedCornerShape(15.dp))
            .padding(16.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Column(modifier = Modifier.weight(1f)) {
            Text(title, color = White, fontWeight = FontWeight.Bold)
            Text(description, color = Color.LightGray, fontSize = 12.sp)
        }

        Switch(
            checked = checked,
            onCheckedChange = onChange,
            colors = SwitchDefaults.colors(
                checkedThumbColor = White,
                checkedTrackColor = Purple
            )
        )
    }
}
