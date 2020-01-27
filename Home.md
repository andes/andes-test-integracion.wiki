## Andes Test Integración

Script para borrar builds de Jenkins:

```script
def jobName = "andes-test-integracion"
def job = Jenkins.instance.getItem(jobName)
job.getBuilds().each {
	if (it.number <= NUMERO_A_BORRAR) {
		it.delete()
	}
}
job.save()
```