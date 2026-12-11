# ==========================================
# TAHAP 1: BUILDER (Meng-compile kode jadi file .jar)
# ==========================================

# Menggunakan image Maven dengan Java 21 untuk proses build, diberi alias 'builder'
FROM maven:3.9.9-eclipse-temurin-21 AS builder

# Menentukan folder kerja utama di dalam container (/app)
WORKDIR /app

# Menyalin file pom.xml terlebih dahulu agar Docker bisa menyimpan cache dependensi
COPY pom.xml .

# Mengunduh semua library/dependensi dari pom.xml secara offline (-B = batch mode / tanpa log interaktif)
# Trik ini bikin build berikutnya jauh lebih cepat selama pom.xml tidak berubah
RUN mvn dependency:go-offline -B

# Menyalin seluruh folder kode sumber (src) ke dalam folder /app di container
COPY src ./src

# Melakukan kompilasi kode menjadi file .jar dan melewati unit test (-DskipTests)
RUN mvn clean package -DskipTests


# ==========================================
# TAHAP 2: RUNNER (Menjalankan aplikasi)
# ==========================================

# Menggunakan image Java 21 JRE (Runtime saja, lebih ringan dari JDK) untuk menjalankan aplikasi
FROM eclipse-temurin:21-jre AS runner

# Menentukan folder kerja di container runner
WORKDIR /app

# Mengambil HANYA file .jar hasil build dari tahap 'builder' tadi dan menamainya app.jar
COPY --from=builder /app/target/billing-service-0.0.1-SNAPSHOT.jar ./app.jar

# Mendokumentasikan bahwa aplikasi di dalam container berjalan di port 4000
EXPOSE 4001
EXPOSE 9001

# Perintah utama yang dieksekusi saat container dijalankan (menjalankan file app.jar)
ENTRYPOINT ["java", "-jar", "app.jar"]
