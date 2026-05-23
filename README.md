data class JobDescription(
    val id: String,
    val title: String,
    val responsibilities: String,
    val requirements: String,
    val attachments: List<String> // File URLs
)

data class StrategyPlan(
    val id: String,
    val strategyName: String,
    val description: String,
    val kpis: List<Kpi>
)

data class Kpi(
    val id: String,
    val name: String,
    val targetValue: Int,
    val currentValue: Int,
    val unit: String
)

data class HrReport(
    val id: String,
    val reportTitle: String,
    val reportText: String,
    val photoUrls: List<String>,
    val videoUrls: List<String>,
    val createdAt: Long
)
