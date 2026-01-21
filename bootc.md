dockerfile로 컨테이너이미지 만드는방식을 실제 장치에 실행할 운영체제 만드는데도 활용.
만들어진 이미지를 bootc-image-builder로 qcow2나 raw, iso 등 usb에 플래싱가능한 확장자로 끄집어낼수도 있다고 함.

개인용 커스텀 데스크톱, pi-gen의 대안으로써 활용해 볼법함.

다만 아직 podman, 페도라생태계에 크게 의존적인듯

운영체제 배포판을 만드는방법이 이렇게 정립이 늦는줄 몰랏음.

---

iso 출력한걸로 GUI인스톨, GUI부팅까지 성공한 템플릿
```bash
git clone https://github.com/vrothberg/fedora-bootc-workstation
cd fedora-bootc-workstation
git rev-parse HEAD # 191413e171f3f501d450c369c8455a847dceeeb5
sudo podman pull quay.io/vrothberg/fedora-bootc-workstation:41
sudo make disk-image # output/bootiso/install.iso
```
