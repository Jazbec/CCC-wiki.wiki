# Navodila za namestitev:

Sledite spodnjim korakom za namestitev potrebnih tehnologij in odvisnosti za projekt, vključno s PyTorch, YOLOv5, OpenCV in drugimi zahtevanimi knjižnicami.

## Namestitev Python okolja:
Če še nimate nameščenega Pythona (različica 3.7 ali novejša), ga namestite na vaš sistem.

## Namestitev PyTorch:
Sledite uradnim navodilom za namestitev PyTorch, ki so prilagojena vašemu sistemu, na uradni spletni strani PyTorch: https://pytorch.org/
Izberite ustrezno namestitveno ukazno vrstico glede na vaš sistem in združljivost z CUDA (če je uporabljena).
Namestite priporočeno različico PyTorch za vašo konfiguracijo.

## Namestitev potrebnih Python knjižnic:
Za namestitev potrebnih knjižnic poženite naslednji ukaz v terminalu ali ukazni vrstici:

* pip install librosa sounddevice opencv-python numpy

## Namestitev YOLOv5:
Klonirajte YOLOv5 repozitorij iz GitHuba z naslednjim ukazom:

* git clone https://github.com/ultralytics/yolov5.git
* cd yolov5
* pip install -r requirements.txt
