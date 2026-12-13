import cv2
import numpy as np

def nesne_bul(maske):
    konturlar, _ = cv2.findContours(maske, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    buyukler = []
    for kontur in konturlar:
        if cv2.contourArea(kontur) > 500:
            buyukler.append(kontur)
    return buyukler

kamera = cv2.VideoCapture(0)
onceki_mesaj = ""

while True:
    ret, kare = kamera.read()
    if not ret:
        break

    hsv = cv2.cvtColor(kare, cv2.COLOR_BGR2HSV)

    mask_blue = cv2.inRange(hsv, np.array([100, 150, 50]), np.array([130, 255, 255]))
    kirmizi1 = cv2.inRange(hsv, np.array([0 ,150, 70]), np.array([10, 255, 255]))
    kirmizi2 = cv2.inRange(hsv, np.array([170, 150, 70]), np.array([179, 255, 255]))
    mask_red = cv2.bitwise_or(kirmizi1, kirmizi2)

    mavi_nesneler = nesne_bul(mask_blue)
    kirmizi_nesneler = nesne_bul(mask_red)

    contuor_blue = kare.copy()
    for kontur in mavi_nesneler:
        cv2.drawContours(contuor_blue, [kontur], -1, (0, 255, 0), 2)
        M = cv2.moments(kontur)
        cx = int(M["m10"] / M["m00"])
        cy = int(M["m01"] / M["m00"])
        cv2.circle(contuor_blue, (cx, cy), 7, (0, 255, 255), -1)

    if len(kirmizi_nesneler) > 0:
        mesaj = "tehdit algilandi"
    elif len(mavi_nesneler) == 0:
        mesaj = "nesne bulunamadi"
    else:
        mesaj = ""

    if mesaj != "" and mesaj != onceki_mesaj:
        print(mesaj)
    onceki_mesaj = mesaj

    cv2.imshow("mask_blue", mask_blue)
    cv2.imshow("mask_red", mask_red)
    cv2.imshow("contuor_blue", contuor_blue)

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

kamera.release()
cv2.destroyAllWindows()
