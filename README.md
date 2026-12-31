# Boiler-app

package com.example.boilermonitoringsimulator

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlinx.coroutines.delay
import kotlin.math.sin

private val Background = Color(0xFF0B1220)
private val Panel = Color(0xFF172438)
private val Cyan = Color(0xFF35C8E8)
private val Orange = Color(0xFFFFA44A)
private val Green = Color(0xFF42D392)
private val Red = Color(0xFFFF5C65)
private val Muted = Color(0xFF9AABC1)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                BoilerApp()
            }
        }
    }
}

@Composable
fun BoilerApp() {
    var temperature by remember { mutableStateOf(92f) }
    var pressure by remember { mutableStateOf(4.5f) }
    var running by remember { mutableStateOf(false) }
    var automatic by remember { mutableStateOf(true) }
    var tick by remember { mutableStateOf(0) }

    var tempHistory by remember {
        mutableStateOf(listOf(92f))
    }
    var pressureHistory by remember {
        mutableStateOf(listOf(4.5f))
    }

    LaunchedEffect(running, automatic) {
        while (running && automatic) {
            delay(1000)
            tick++

            temperature = (
                temperature + 0.7f +
                    sin(tick / 4f) * 1.2f
                ).coerceIn(25f, 250f)

            pressure = (
                pressure + 0.025f +
                    sin(tick / 5f) * 0.06f
                ).coerceIn(0f, 12f)

            tempHistory = (tempHistory + temperature).takeLast(30)
            pressureHistory = (pressureHistory + pressure).takeLast(30)
        }
    }

    val critical = temperature >= 200f || pressure >= 10f
    val warning = temperature >= 170f || pressure >= 8f

    val status = when {
        critical -> "CRITICAL"
        warning -> "WARNING"
        running -> "NORMAL"
        else -> "STANDBY"
    }

    val statusColor = when {
        critical -> Red
        warning -> Orange
        running -> Green
        else -> Muted
    }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .background(Background)
            .verticalScroll(rememberScrollState())
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {

        // HEADER
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Column {
                Text(
                    "INDUSTRIAL MONITORING",
                    color = Cyan,
                    fontSize = 11.sp,
                    fontWeight = FontWeight.Bold
                )
                Text(
                    "Boiler Dashboard",
                    color = Color.White,
                    fontSize = 25.sp,
                    fontWeight = FontWeight.Bold
                )
                Text(
                    "Temperature & Pressure Simulator",
                    color = Muted,
                    fontSize = 12.sp
                )
            }

            Surface(
                color = Panel,
                shape = RoundedCornerShape(12.dp)
            ) {
                Column(
                    modifier = Modifier.padding(12.dp),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    Text("SYSTEM", color = Muted, fontSize = 10.sp)
                    Text(
                        status,
                        color = statusColor,
                        fontWeight = FontWeight.Bold
                    )
                }
            }
        }

        // BOILER VISUAL
        PanelCard {
            Text(
                "BOILER UNIT - B01",
                color = Muted,
                fontSize = 12.sp,
                fontWeight = FontWeight.Bold
            )

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 12.dp),
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.Center
            ) {
                Column(horizontalAlignment = Alignment.CenterHorizontally) {
                    Text("♨", fontSize = 54.sp, color = Orange)
                    Text(
                        "STEAM BOILER",
                        color = Color.White,
                        fontWeight = FontWeight.Bold
                    )
                    Text(
                        "SIMULATED PROCESS",
                        color = Muted,
                        fontSize = 10.sp
                    )
                }
            }

            HorizontalDivider(color = Color(0xFF314258))

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(top = 12.dp),
                horizontalArrangement = Arrangement.SpaceBetween
            ) {
                Text("Temperature sensor: T-01", color = Muted, fontSize = 11.sp)
                Text("Pressure sensor: P-01", color = Muted, fontSize = 11.sp)
            }
        }

        // GAUGES
        Text(
            "LIVE MEASUREMENTS",
            color = Color.White,
            fontSize = 15.sp,
            fontWeight = FontWeight.Bold
        )

        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            GaugeCard(
                modifier = Modifier.weight(1f),
                title = "TEMPERATURE",
                value = temperature,
                max = 250f,
                unit = "°C",
                color = Orange
            )

            GaugeCard(
                modifier = Modifier.weight(1f),
                title = "PRESSURE",
                value = pressure,
                max = 12f,
                unit = "bar",
                color = Cyan
            )
        }

        // STATUS
        PanelCard {
            Text(
                "SYSTEM STATUS",
                color = Color.White,
                fontWeight = FontWeight.Bold
            )

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(top = 12.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                Box(
                    Modifier
                        .size(11.dp)
                        .background(statusColor, RoundedCornerShape(50))
                )
                Spacer(Modifier.width(10.dp))
                Text(status, color = statusColor, fontWeight = FontWeight.Bold)
                Spacer(Modifier.weight(1f))
                Text(
                    if (running) "SIMULATION RUNNING" else "SIMULATION STOPPED",
                    color = Muted,
                    fontSize = 10.sp
                )
            }

            if (critical) {
                Text(
                    "Critical simulated limit exceeded!",
                    color = Red,
                    fontWeight = FontWeight.Bold,
                    modifier = Modifier.padding(top = 12.dp)
                )
            } else if (warning) {
                Text(
                    "Simulated warning threshold reached.",
                    color = Orange,
                    modifier = Modifier.padding(top = 12.dp)
                )
            }
        }

        // MODE SELECTION
        PanelCard {
            Text(
                "SIMULATION MODE",
                color = Color.White,
                fontWeight = FontWeight.Bold
            )

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(top = 12.dp),
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                Button(
                    onClick = { automatic = true },
                    modifier = Modifier.weight(1f),
                    colors = ButtonDefaults.buttonColors(
                        containerColor = if (automatic) Cyan else Color(0xFF29384C)
                    )
                ) {
                    Text("AUTO", color = Color.White)
                }

                Button(
                    onClick = { automatic = false },
                    modifier = Modifier.weight(1f),
                    colors = ButtonDefaults.buttonColors(
                        containerColor = if (!automatic) Cyan else Color(0xFF29384C)
                    )
                ) {
                    Text("MANUAL", color = Color.White)
                }
            }

            Text(
                if (automatic)
                    "Automatic sensor simulation is selected."
                else
                    "Adjust the simulated sensor values below.",
                color = Muted,
                fontSize = 12.sp,
                modifier = Modifier.padding(top = 8.dp)
            )

            Text(
                "Temperature: ${temperature.toInt()} °C",
                color = Color.White,
                modifier = Modifier.padding(top = 16.dp)
            )

            Slider(
                value = temperature,
                onValueChange = {
                    temperature = it
                    tempHistory = (tempHistory + it).takeLast(30)
                },
                valueRange = 25f..250f,
                enabled = !automatic
            )

            Text(
                "Pressure: ${"%.1f".format(pressure)} bar",
                color = Color.White
            )

            Slider(
                value = pressure,
                onValueChange = {
                    pressure = it
                    pressureHistory = (pressureHistory + it).takeLast(30)
                },
                valueRange = 0f..12f,
                enabled = !automatic
            )
        }

        // SIMULATION CONTROLS
        PanelCard {
            Text(
                "SIMULATION CONTROL",
                color = Color.White,
                fontWeight = FontWeight.Bold
            )

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(top = 14.dp),
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                Button(
                    onClick = { running = true },
                    enabled = !running,
                    modifier = Modifier.weight(1f),
                    colors = ButtonDefaults.buttonColors(
                        containerColor = Green
                    )
                ) {
                    Text("START")
                }

                Button(
                    onClick = { running = false },
                    enabled = running,
                    modifier = Modifier.weight(1f),
                    colors = ButtonDefaults.buttonColors(
                        containerColor = Red
                    )
                ) {
                    Text("STOP")
                }
            }

            OutlinedButton(
                onClick = {
                    running = false
                    temperature = 92f
                    pressure = 4.5f
                    tick = 0
                    tempHistory = listOf(92f)
                    pressureHistory = listOf(4.5f)
                },
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("RESET SIMULATION", color = Color.White)
            }
        }

        // LIVE GRAPHS
        Text(
            "REAL-TIME TREND ANALYSIS",
            color = Color.White,
            fontSize = 15.sp,
            fontWeight = FontWeight.Bold
        )

        TrendChart(
            title = "Temperature Trend",
            values = tempHistory,
            maximum = 250f,
            unit = "°C",
            lineColor = Orange
        )

        TrendChart(
            title = "Pressure Trend",
            values = pressureHistory,
            maximum = 12f,
            unit = "bar",
            lineColor = Cyan
        )

        Text(
            "BOILER MONITORING SIMULATOR | EDUCATIONAL USE ONLY",
            color = Muted,
            fontSize = 10.sp,
            modifier = Modifier
                .fillMaxWidth()
                .padding(vertical = 12.dp),
            textAlign = androidx.compose.ui.text.style.TextAlign.Center
        )
    }
}

@Composable
fun PanelCard(content: @Composable ColumnScope.() -> Unit) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.cardColors(containerColor = Panel)
    ) {
        Column(
            modifier = Modifier.padding(16.dp),
            content = content
        )
    }
}

@Composable
fun GaugeCard(
    modifier: Modifier,
    title: String,
    value: Float,
    max: Float,
    unit: String,
    color: Color
) {
    PanelCard {
        Column(
            modifier = Modifier.fillMaxWidth(),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(
                title,
                color = Muted,
                fontSize = 11.sp,
                fontWeight = FontWeight.Bold
            )

            Canvas(
                modifier = Modifier
                    .fillMaxWidth()
                    .height(95.dp)
                    .padding(top = 12.dp)
            ) {
                val stroke = 12.dp.toPx()
                val left = 8.dp.toPx()
                val top = 8.dp.toPx()
                val width = size.width - 16.dp.toPx()
                val height = size.height * 1.7f

                drawArc(
                    color = Color(0xFF35465B),
                    startAngle = 180f,
                    sweepAngle = 180f,
                    useCenter = false,
                    topLeft = androidx.compose.ui.geometry.Offset(left, top),
                    size = androidx.compose.ui.geometry.Size(width, height),
                    style = Stroke(stroke, cap = StrokeCap.Round)
                )

                drawArc(
                    color = color,
                    startAngle = 180f,
                    sweepAngle = 180f * (value / max).coerceIn(0f, 1f),
                    useCenter = false,
                    topLeft = androidx.compose.ui.geometry.Offset(left, top),
                    size = androidx.compose.ui.geometry.Size(width, height),
                    style = Stroke(stroke, cap = StrokeCap.Round)
                )
            }

            Text(
                String.format("%.1f", value),
                color = Color.White,
                fontSize = 25.sp,
                fontWeight = FontWeight.Bold
            )

            Text(unit, color = color, fontSize = 12.sp)
        }
    }
}

@Composable
fun TrendChart(
    title: String,
    values: List<Float>,
    maximum: Float,
    unit: String,
    lineColor: Color
) {
    PanelCard {
        Text(title, color = Color.White, fontWeight = FontWeight.Bold)
        Text(
            "Latest: ${"%.1f".format(values.lastOrNull() ?: 0f)} $unit",
            color = lineColor,
            fontSize = 12.sp,
            modifier = Modifier.padding(top = 4.dp)
        )

        Canvas(
            modifier = Modifier
                .fillMaxWidth()
                .height(135.dp)
                .padding(top = 12.dp)
        ) {
            val left = 4.dp.toPx()
            val right = size.width - 4.dp.toPx()
            val top = 8.dp.toPx()
            val bottom = size.height - 8.dp.toPx()
            val chartHeight = bottom - top

            for (i in 0..4) {
                val y = top + chartHeight * i / 4f
                drawLine(
                    Color(0xFF34465D),
                    androidx.compose.ui.geometry.Offset(left, y),
                    androidx.compose.ui.geometry.Offset(right, y),
                    strokeWidth = 1.dp.toPx()
                )
            }

            if (values.size > 1) {
                val path = Path()
                values.forEachIndexed { index, item ->
                    val x = left +
                        (right - left) * index / (values.size - 1).toFloat()
                    val y = bottom -
                        (item / maximum).coerceIn(0f, 1f) * chartHeight

                    if (index == 0) path.moveTo(x, y)
                    else path.lineTo(x, y)
                }

                drawPath(
                    path = path,
                    color = lineColor,
                    style = Stroke(
                        width = 3.dp.toPx(),
                        cap = StrokeCap.Round
                    )
                )
            }
        }
    }
}
