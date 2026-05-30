# Evaluaci-n-N-2-DRY7122
import requests
import urllib.parse

url_base = "https://www.mapquestapi.com/directions/v2/route?"
llave_api = "8jo104VDLzLR1LEeARlmM76VWeCawF4q" 

print("*"*60)
print("   PLANIFICADOR DE VIAJES MAPQUEST (VERSIÓN ONLINE)   ")
print("*"*60)

while True:
    ciudad_origen = input("\nIngrese Ciudad de Origen (escriba 'q' para salir): ").strip()
    if ciudad_origen.lower() == 'q':
        print("Finalizando el programa. ¡Hasta pronto!")
        break
        
    ciudad_destino = input("Ingrese Ciudad de Destino (escriba 'q' para salir): ").strip()
    if ciudad_destino.lower() == 'q':
        print("Finalizando el programa. ¡Hasta pronto!")
        break
        
    url_final = url_base + urllib.parse.urlencode({"key": llave_api, "from": ciudad_origen, "to": ciudad_destino})
    
    respuesta = requests.get(url_final)
    datos_json = respuesta.json()
    
    estado = datos_json["info"]["statuscode"]
    
    if estado == 0:
        datos_ruta = datos_json["route"]
        
        millas = datos_ruta["distance"]
        kilometros = millas * 1.609344
        
        seg_totales = datos_ruta["time"]
        horas = seg_totales // 3600
        minutos = (seg_totales % 3600) // 60
        segundos = seg_totales % 60
        
        rendimiento_km_l = 12.0
        litros_combust = kilometros / rendimiento_km_l
        
        print("\n" + "="*55)
        print(f"REPORTE DEL VIAJE: {ciudad_origen.upper()} ---> {ciudad_destino.upper()}")
        print("="*55)
        print(f"Distancia Total : {kilometros:.2f} km")
        print(f"Tiempo Estimado : {horas} hrs, {minutos} mins y {segundos} segs")
        print(f"Combustible req : {litros_combust:.2f} litros")
        print("="*55)
        
        print("\nINSTRUCCIONES PASO A PASO:")
        paso_num = 1
        for tramo in datos_ruta["legs"]:
            for maniobra in tramo["maneuvers"]:
                distancia_tramo_km = maniobra['distance'] * 1.609344
                print(f"{paso_num}. {maniobra['narrative']} ({distancia_tramo_km:.2f} km)")
                paso_num += 1
    else:
        print("\n[ERROR] No se pudo calcular la ruta. Verifica el nombre de las ciudades o tu API Key.")
