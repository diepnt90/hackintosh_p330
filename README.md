# Bàn giao cho AI — EFInew của Lenovo P330

Ngày lập: **27/11/2026**, múi giờ Việt Nam. Đây là hồ sơ trạng thái lúc tạo EFI, không phải báo cáo sau khi cài xong.

## Cập nhật quan trọng — lỗi boot loop sau khi cài macOS (30/11/2026)

Chủ máy xác nhận: sau khi hoàn tất cài đặt, máy bị khởi động lặp (boot loop), không vào được macOS với cấu hình ban đầu. **Phải đặt `SecureBootModel=Disabled` thì mới boot vào macOS được.**

Cách khắc phục trên Lenovo P330 này:

1. Sao lưu và mở `EFI/OC/config.plist` của EFI thực sự dùng để boot.
2. Tại `Misc → Security → SecureBootModel`, đổi giá trị kiểu String từ `Default` thành `Disabled`.
3. Lưu cấu hình, khởi động lại qua OpenCore và chọn macOS. Nếu dùng cấu hình verbose để chẩn đoán, áp dụng cùng giá trị cho bản đó trước khi sử dụng.

Đây là kết quả boot thực tế do chủ máy xác nhận, không phải chỉ kiểm tra tĩnh. `SecureBootModel` là thiết lập Apple Secure Boot của OpenCore, khác với UEFI Secure Boot trong BIOS và SIP. Việc tắt làm giảm bảo vệ Apple Secure Boot; không tự ý bật lại hoặc thay đổi SIP/AMFI để xử lý lỗi này. Chưa xác nhận phiên bản/build macOS sau cài, vị trí EFI đang boot hoặc kết quả sleep/wake, USB và dual boot sau thay đổi.

## 1. Đọc mục này trước khi chẩn đoán

Chủ máy yêu cầu tạo EFI mới từ thư mục EFI đang dùng, tối ưu cho Lenovo P330, và yêu cầu **viết lại cả SSDT**. Chủ máy xác nhận: **cứ cấu hình CPU như Intel Core i7-8700 bản thường**. Hệ điều hành đích được lấy là **macOS Big Sur 11.x** vì trước đó vừa tạo USB bộ cài Big Sur. Máy đang chạy khi thu thập dữ liệu là **macOS Monterey 12.7.6, build 21H1320**, bằng EFI cũ.

**EFInew chưa được boot thử tại thời điểm bàn giao.** Kết quả đọc phần cứng/XCPM/âm thanh/Wi-Fi trong phiên xây dựng thuộc EFI cũ đang chạy. Không được dùng chúng để khẳng định bản EFInew đã hoạt động ổn định, hoặc suy ra Big Sur đã cài thành công.

Đã hoàn thành tạo file, biên dịch AML và kiểm tra tĩnh. Chưa kiểm tra thực tế boot, sleep/wake, USB 3, Quick Sync/DRM, Turbo, điện năng, nhiệt độ, tải kéo dài hoặc AirDrop/Handoff trên bản mới. Sau này hãy hỏi lại chủ máy đang dùng phiên bản macOS nào, đã boot từ EFI nào và đã sửa gì kể từ hồ sơ này.

## 2. Vị trí và ý nghĩa các file

Đường dẫn lúc tạo trên máy:

```text
/Users/diepnguyen/Desktop/codex/
├── EFI/                         Bản nguồn của chủ máy, không sửa
├── EFInew/
│   ├── EFI/                     Nội dung để đưa lên phân vùng EFI
│   │   ├── BOOT/BOOTx64.efi
│   │   ├── OC/config.plist       Cấu hình mặc định đang hoạt động trong bộ mới
│   │   ├── OC/ACPI/              5 AML mới, không giữ 7 AML cũ ở đây
│   │   ├── OC/Kexts/
│   │   ├── OC/Drivers/
│   │   ├── OC/Resources/
│   │   └── Microsoft/           Giữ từ bản nguồn
│   ├── Optional/
│   │   ├── config-verbose.plist
│   │   ├── USB-discovery-1/USBPorts.kext/
│   │   └── USB-discovery-2/USBPorts.kext/
│   ├── Utilities/
│   │   ├── ocvalidate           Đúng phiên bản 1.0.8
│   │   ├── macserial
│   │   └── check-runtime.command
│   ├── Documentation/
│   │   ├── validation.txt
│   │   ├── build-manifest.json
│   │   ├── EFI-SHA256SUMS.txt
│   │   ├── OpenCore-1.0.8-Configuration.pdf
│   │   └── ACPI-Sources/        DSL, log compile và hash bảng OEM tham chiếu
│   ├── README-VI.md             Hướng dẫn dùng/thử boot chi tiết
│   └── README-AI-HANDOFF.md      File này
└── .efinew-work/                 Tài liệu xây dựng và dữ liệu thô tại máy
```

Nếu chủ máy đã di chuyển thư mục, dùng cấu trúc tương đối thay vì giả định đường dẫn tuyệt đối còn đúng. Bộ dùng để boot là **EFInew/EFI**, không phải cả thư mục EFInew. Chưa tự chép bản mới lên USB hoặc EFI ổ trong; chưa đổi boot order, reset NVRAM, đổi BIOS hoặc sửa pmset.

Thư mục `.efinew-work` có gói tải về, metadata release, script Ruby, iASL, DSDT/OEM SSDT đã xuất và giải mã, báo cáo IORegistry/phần cứng. Có thể chứa MAC, serial, định danh SMBIOS và bảng MSDM chứa khóa Windows; **không yêu cầu đăng công khai cả thư mục hoặc toàn bộ dump**. Khi chia sẻ config, che SystemSerialNumber, MLB, SystemUUID và ROM. Các file hash không thay thế cho dump ACPI gốc.

## 3. Phần cứng đã xác định

| Thành phần | Thông tin |
|---|---|
| Máy | Lenovo ThinkStation P330; DSDT/OEM table ID `TC-M1U` |
| CPU cấu hình đích | Core i7-8700 bản thường, Coffee Lake, 6 nhân/12 luồng, theo yêu cầu chủ máy |
| CPU đọc trong phiên cũ | family 6, model 158, stepping 10; brand string `Genuine Intel(R) CPU 0000 @ 2.90GHz` |
| CPU ACPI | `\_SB.PR00` là ProcessorObj; các processor tiếp theo cũng có trong DSDT |
| GPU rời | AMD Radeon Pro WX 4100 4 GB, PCI `1002:67e3`, kết nối PCIe x8 lúc đọc |
| iGPU | Intel UHD Graphics 630, PCI `8086:3e92` |
| Wi-Fi | Broadcom PCI `14e4:43a0`, subsystem Apple `0x0117`, giao diện en1 lúc đọc |
| Bluetooth | BRCM20702 Hub, controller Apple USB `05ac:828f`, nằm dưới **HS14** của XHC |
| SSD | WD PC SN740 SDDQNQD-256G-1006, 256 GB, firmware HPS3T, PCI `15b7:5017` |
| NVMe ACPI | `\_SB.PCI0.RP21.PXSX`, RP21 tại PCI 00:1b.0 |
| Ethernet | Intel I219-LM7, PCI `8086:15bb` |
| Audio | Realtek ALC235, codec `10ec:0235`, HDA PCI `8086:a348`, tại 00:1f.3 |
| USB controller | Intel XHC `8086:a36d`, tại 00:14.0 |

Brand string khác i7-8700 bán lẻ đã được phát hiện và báo cho chủ máy; chủ máy vẫn yêu cầu lấy i7-8700 thường làm đích. Không tự thêm CPUID spoof, vô hiệu hóa XCPM hoặc đổi CPU profile chỉ dựa vào tên CPU. Cũng không giả định đã đo được xung/TDP của chip bán lẻ thực tế.

Chưa xác nhận độc lập phiên bản BIOS, form factor/machine type chính xác, RAM, trạng thái CFG Lock/MSR 0xE2, MAT hoặc từng tùy chọn BIOS.

## 4. Bootloader và kext đang có trong bản mới

OpenCore **1.0.8 RELEASE**. BOOTx64, OpenCore, OpenRuntime, OpenCanopy và ResetNvramEntry được lấy từ cùng gói phát hành chính thức. HfsPlus.efi và Resources giữ từ bản nguồn.

Thứ tự Kernel/Add:

1. Lilu 1.7.2
2. VirtualSMC 1.3.8
3. SMCProcessor 1.3.8
4. SMCSuperIO 1.3.8
5. WhateverGreen 1.7.1
6. AppleALC 1.9.8
7. IntelMausi 1.0.8
8. NVMeFix 1.1.3
9. USBPorts 1.0 — injector lấy từ chủ máy rồi chỉnh model/HS14; đây không phải kext Acidanthera tải mới.

IntelMausi.kext thay IntelMausiEthernet.kext 2.5.4 từ bản cũ; không nạp đồng thời hai driver này.

URL release, ngày phát hành và SHA-256 gói nằm trong build-manifest.json. Đã so digest GitHub khi metadata cung cấp; riêng IntelMausi không có digest upstream, chỉ ghi SHA-256 cục bộ. Không tự diễn giải version trong file này là bản mới nhất ở một ngày tương lai.

## 5. Năm SSDT được viết lại và biên dịch mới

Đã xuất bảng bằng API IOKit giống MaciASL: gọi IORegistryEntryCreateCFProperty cho thuộc tính `ACPI Tables` của AppleACPIPlatformExpert. `ioreg` liệt kê thông thường không hiển thị thuộc tính này, nhưng API trực tiếp đọc được.

DSDT tham chiếu dài **313112 byte**, OEM LENOVO, table ID TC-M1U. Dump từ hệ thống đang chạy chứa DSDT, 10 OEM SSDT và 7 SSDT cũ đã được OpenCore inject. Đã tách nhóm OEM trước khi phân tích. Các bảng OEM giải mã riêng được bằng iASL; lần giải mã gộp toàn bộ gặp tên OEM trùng, vì vậy không coi phép giải mã gộp là kiểm tra namespace thành công.

Cả 5 bảng mới mang OEM ID `P330OC`, có DSL và log compile đi kèm. Không bảng AML mới nào trùng nhị phân với AML cũ.

| File AML | Thiết kế và căn cứ |
|---|---|
| SSDT-PLUG-P330.aml | Gắn `plugin-type=1` tại `\_SB.PR00` chỉ khi Darwin. DSDT có Processor tại đúng đường dẫn này. Không chèn P-state/C-state hoặc giá trị điện áp cố định. |
| SSDT-EC-USBX-P330.aml | Thêm fake EC tại `\_SB.PCI0.LPCB.EC` và USBX tại `\_SB.USBX`, _STA chỉ bật cho Darwin. OEM `H_EC._STA` đã trả Zero nên không rename, không tạo override _STA trùng. USBX giữ current budgets tương ứng USBPorts. |
| SSDT-AWAC-P330.aml | DSDT định nghĩa `STAS` là **FieldUnit**, không phải Name integer. Bảng mới ghi STAS=1 trong Darwin khi nạp: OEM `LPCB.RTC._STA` bật, `_SB.AWAC._STA` tắt theo logic firmware sẵn có. Không tạo RTC mới, không override root _INI. |
| SSDT-PMC-P330.aml | Expose PMCR/APP9876 dưới LPCB, riêng Darwin, MMIO `0xFE000000`, dài `0x10000`. DSDT có vùng PCH reserved bao phủ; không đưa vùng SPI kế bên vào cửa sổ PMC. |
| SSDT-SBUS-MCHC-P330.aml | Thêm `PCI0.MCHC` và `PCI0.SBUS.BUS0`, riêng Darwin. Không thay SBUS._DSM OEM. Hai node bổ sung không có trong bảng OEM đã phân tích. |

7 AML cũ trong EFI nguồn là SSDT-SBUS, SSDT-EC, SSDT-MCHC, SSDT-PMC, SSDT-PLUG, SSDT-RTCAWAC, SSDT-USBX. **Không nạp lại chúng cùng 5 bảng mới**, tránh định nghĩa trùng.

ACPI/Delete và ACPI/Patch đều rỗng. Không thay DSDT toàn phần. Không thêm IRQ/HPET fix, XOSI, RTC range patch hay bản vá tắt wake hàng loạt khi chưa có lỗi/bằng chứng.

## 6. Các lựa chọn cấu hình quan trọng

- SMBIOS: **iMac19,1**. Bản nguồn là iMac20,2. Serial/MLB/UUID mới được tạo cục bộ đúng model, ROM giữ từ nguồn. Có thể cần đăng nhập lại iServices sau khi thay định danh; đừng tạo thêm serial mỗi lần thử sửa lỗi.
- UpdateSMBIOSMode=Custom và CustomSMBIOSGuid=True giữ thành cặp từ bản nguồn.
- iGPU: `PciRoot(0x0)/Pci(0x2,0x0)` → AAPL,ig-platform-id Data `0300913E`, headless, đúng giá trị thấy trên hệ thống cũ. Màn hình dự kiến cắm vào WX4100.
- WX4100: dùng WhateverGreen, không spoof GPU, không áp framebuffer/connector giả và không thêm agdpmod=pikera cho card Polaris này.
- Audio: `PciRoot(0x0)/Pci(0x1f,0x3)` → layout-id Data `48000000` = 72. Trên hệ thống cũ, AppleALC nhận alc-layout-id=72 và chuyển layout nội bộ thành 7. **Không nhầm layout nội bộ 7 với yêu cầu phải đổi layout-id sang 7.**
- Wi-Fi/BT: nhắm tới driver gốc Big Sur cho phần cứng Apple đang có; không thêm AirportBrcmFixup/BrcmPatchRAM chỉ vì tên chung BCM43xx.
- Bỏ AMFIPass, IOSkywalkFamily, IO80211FamilyLegacy cùng AirPortBrcmNIC plugin inject và Kernel/Block phục vụ downgrade IOSkywalk. Bỏ RestrictEvents và các giá trị Add revcpu/revcpuname/revpatch; giữ Delete để dọn biến NVRAM cũ khi boot bản mới.
- SIP: csr-active-config Data `00000000`. SecureBootModel=Default lúc tạo EFI; **sau cài phải đổi thành Disabled để khắc phục boot loop (xem cập nhật đầu README)**. DmgLoading=Signed, Vault=Optional. Không tự tắt SIP/AMFI để xử lý một lỗi chưa xác định. Bản này không dành cho OS mới đã root-patch OCLP.
- Boot-args thường: `debug=0x100 keepsyms=1`. Bản verbose có thêm `-v`, AppleDebug=True, Target=67. Bản thường Target=0, ApplePanic=True. DisableWatchDog=True được giữ từ nguồn.
- HideAuxiliary=True; Reset NVRAM trong menu phụ. Reset NVRAM chưa được thực hiện.
- XCPM: DummyPowerManagement=False, Cpuid1Data/Mask rỗng, AppleXcpmForceBoost=False, AppleXcpmExtraMsrs=False. Không có CPUFriend/DataProvider.
- AppleXcpmCfgLock=True được giữ vì chưa xác nhận MSR 0xE2 đã mở khóa. Chỉ cân nhắc False sau khi có bằng chứng về CFG Lock; không flash/sửa BIOS bằng offset từ máy khác.
- NVMeFix dùng cơ chế APST mặc định. Không ép -nvmefaspm, không disable APST, không chỉnh timeout SSD. Quan sát RP21 của hệ thống cũ có pci-aspm-default=2, không ép lại ASPM cho mọi thiết bị.
- DisableIoMapper=True, XhciPortLimit=False, SetApfsTrimTimeout=-1. Không thêm USBInjectAll hoặc NVMe driver UEFI riêng.
- PowerTimeoutKernelPanic=True được giữ từ nguồn: đây là workaround, **không phải bằng chứng sleep/power transition đã được sửa tận gốc**.

Booter memory quirks quan trọng giữ từ nguồn:

```text
AvoidRuntimeDefrag=True        DevirtualiseMmio=True
EnableWriteUnprotector=True    RebuildAppleMemoryMap=False
SyncRuntimePermissions=True    SetupVirtualMap=True
ProtectUefiServices=True       ProvideCustomSlide=True
EnableSafeModeSlide=True       ForceExitBootServices=False
ResizeAppleGpuBars=-1
```

Schema bổ sung theo Sample.plist của OpenCore 1.0.8, có FixupAppleEfiImages=True trong cấu hình cuối. Không có kết luận rằng mọi quirk đều được chứng minh cần thiết; ưu tiên tương thích với cấu hình nguồn đang boot. Khi gặp lỗi trước kernel, đối chiếu tài liệu 1.0.8 và log, không thay đồng loạt theo preset mainboard khác. Đọc config thực tế nếu file này và config về sau không còn giống nhau.

## 7. Giới hạn USB đã biết — ưu tiên khi xử lý sleep/BT/USB chậm

Map gốc có đúng **7 logical ports**: 2, 4, 5, 6, 7, 8, 14; tên UK02/UK04/UK05/UK06/UK07/UK08/UK14. **Không có SuperSpeed port** trong map mặc định. USB 3 SanDisk lúc đọc đang chạy qua nhánh AppleUSB20XHCIPort.

Chỉnh đã áp dụng:

- Model của USBPorts đổi từ iMac20,2 sang iMac19,1 để khớp SMBIOS mới. Tên personality cũ có chữ iMac19,1 không phải tiêu chí duy nhất; cần đọc khóa `model` thực tế.
- UK14/HS14 được đổi UsbConnector và usb-port-type thành **255 (Internal)** vì cây IORegistry xác nhận BRCM20702/Bluetooth ở đó.
- Giữ các port khác như nguồn. Không giả nhận đã hoàn thành map USB 3 hoặc USB-C.

Map dò riêng:

- Optional/USB-discovery-1: 7 port gốc + SS01..SS08 tại 0x11..0x18 = 15 port.
- Optional/USB-discovery-2: 7 port gốc + SS09..SS10 tại 0x19..0x1A = 9 port.

SS01..SS10 có trong namespace ACPI nhưng **không chứng minh tất cả đều được nối ra cổng vật lý**. Type 3 trong map dò là tạm thời, chưa xác định USB-C. Chỉ thay một map vào USB thử nghiệm mỗi lần, giữ đúng tên USBPorts.kext, reboot rồi cắm USB 2/USB 3 từng cổng và thử hai chiều USB-C nếu có. Map cuối chỉ giữ cổng thực dùng, HS14 và các companion đúng; tối đa 15 logical ports/controller. Không dùng map dò để tuyên bố sleep đã chuẩn.

## 8. Thiết lập điện hệ điều hành trước khi cài

Đọc từ macOS 12.7.6 cũ:

```text
sleep=0                 hibernatemode=3
standby=1               powernap=0
proximitywake=1         womp=0
tcpkeepalive=1           displaysleep=10
disksleep=10
```

Đã đọc, **không sửa**. sleep=0 nghĩa là tự động ngủ đang tắt trong OS cũ. Sau khi cài Big Sur cần đọc lại pmset, không giả định thông số cũ còn nguyên. Không nhầm việc máy không tự sleep với lỗi SSDT; cũng không tự dùng pmset để che lỗi USB wake. Chưa đo XCPM/điện năng sau khi dùng SMBIOS mới.

## 9. USB cài Big Sur và điều chưa triển khai

Trước khi tạo EFInew đã chạy createinstallmedia của Apple thành công: copy 100%, making disk bootable, bộ cài tại `/Volumes/Install macOS Big Sur`.

Ở lần kiểm tra USB đó, disk3 là USB vật lý ngoài khoảng 61.5 GB; disk3s1 sau định dạng là **Apple_HFS**, không phải phân vùng EFI FAT32. Bảng phân vùng lúc đó không liệt kê ESP riêng. Vì vậy **đừng giả định disk3s1 là ESP để chép OpenCore**. Chưa mount/tạo ESP, chưa chép EFInew lên USB. Device identifier có thể đổi sau reboot/rút cắm; luôn đọc lại diskutil list/info trước mọi thao tác ổ đĩa. Không eraseDisk chỉ để thêm EFI nếu cần giữ bộ cài.

Chỉ nên thay EFI ổ trong sau khi đã boot thử USB thành công và có bản sao đường lui. Chưa thay đổi BIOS, firmware SSD hoặc GPU VBIOS.

## 10. Kiểm tra đã làm và ý nghĩa

Kết quả đầy đủ ở Documentation/validation.txt:

- Cả 5 DSL được iASL 20200925 biên dịch với **0 Errors, 0 Warnings, 0 Remarks**.
- Kiểm tra chữ ký SSDT, chiều dài header và checksum ACPI của từng AML.
- Mọi AML đều khác nhị phân so với 7 bảng nguồn.
- ocvalidate **1.0.8** cho config thường và verbose: **No issues found**.
- plutil -lint cho các plist trong bộ mới: đạt.
- Kiểm tra tồn tại driver, kext executable/plist, ACPI và thứ tự phụ thuộc Lilu/VirtualSMC.
- Kiểm tra model USB map, giới hạn số port, HS14 Internal.
- So SHA-256 toàn bộ file EFI nguồn trước/sau: không thay đổi.
- Có EFI-SHA256SUMS.txt cho nội dung EFInew/EFI lúc tạo. Nếu sửa cấu hình sau này hash khác là điều dự kiến; ghi lại thay đổi.

**Đây là kiểm tra tĩnh.** Không phải phép chạy AML trong firmware thật, không phải kiểm thử boot và không chứng minh ổn định điện/nhiệt. Không có benchmark trước/sau. X86PlatformPlugin được quan sát đang gắn trên OS cũ, không phải xác nhận mới.

## 11. Quy trình để AI tiếp theo xử lý lỗi

1. Xác nhận hệ điều hành/phiên bản/build, bước lỗi (trước picker, trước kernel, installer, sau cài, sleep/wake), BIOS có thay đổi không, USB map nào đang dùng, và boot thực sự từ USB hay ổ trong.
2. Đọc config.plist/ACPI/kext **hiện tại**, so với build-manifest và SHA-256 gốc. Không coi file bàn giao là cấu hình hiện tại nếu chủ máy đã sửa.
3. Sao lưu EFI boot được và EFI định sửa. Đổi một nhóm nguyên nhân mỗi lần, ghi tên file/khóa, giá trị trước/sau, lý do và kết quả; không thay cả bộ EFI từ forum.
4. Boot lỗi: dùng bản Optional/config-verbose.plist trên USB thử nghiệm sau khi sao lưu config; giữ đúng tên hoạt động là config.plist. Thu ảnh toàn màn hình và các dòng trước lỗi, log OpenCore hoặc panic nếu có. Không suy nguyên nhân chỉ từ dòng cuối.
5. Khi vào OS: chạy `Utilities/check-runtime.command` để đọc XCPM, NVMe APST/power proxy, port type USB, pmset, sleep assertions và đồ họa. Script chỉ đọc, không dùng sudo và không đổi hệ thống. Nó báo **boot hiện tại**, không tự chứng minh boot từ EFInew.
6. Sleep/BT/USB chậm: kiểm tra map HS/SS, HS14 Internal, thiết bị USB đánh thức và pmset trước; không thêm SSDT GPRW/XPRW, hibernation hoặc tắt wake toàn cục tùy tiện.
7. Audio: layout 72 là lựa chọn nguồn có bằng chứng đang được nhận trên ALC235. Thử từng đầu ra/jack; phân biệt layout inject 72 với layout nội bộ 7.
8. Wi-Fi/BT: xác nhận ID phần cứng và OS trước. Bộ này không cần các downgrade Sonoma cho Big Sur. Nếu chủ máy đổi card hoặc lên OS mới thì phải đánh giá lại, không mặc định giữ/bỏ kext theo hồ sơ cũ.
9. NVMe: đọc panic/firmware/APST nếu có lỗi wake hoặc timeout. Chưa có bằng chứng SN740 này lỗi; không thêm patch SSD chỉ vì một model gần giống trên forum.
10. Sau sửa: dùng ocvalidate đúng phiên bản bootloader, plutil và kiểm tra đường dẫn/thứ tự kext. Nếu đổi OpenCore phải đồng bộ BOOTx64/OpenCore/OpenRuntime/OpenCanopy/schema; nếu đổi SSDT phải lưu DSL, compile log và xác nhận không nạp bảng trùng.
11. Không tự động cập nhật OpenCore/kext, đổi SMBIOS/serial, reset NVRAM, hạ SIP hoặc flash BIOS khi chưa gắn với nguyên nhân cụ thể. Có bản boot được thì giữ nguyên làm đường lui.

## 12. Nguồn và phạm vi nghiên cứu trước đó

Đã đọc hướng dẫn chủ máy gửi và đối chiếu tài liệu dự án:

- https://lzhoang2801.github.io/gathering-files/opencore-efi/
- https://lzhoang2801.github.io/gathering-files/mapping-usb/
- https://dortania.github.io/OpenCore-Install-Guide/config.plist/coffee-lake.html
- https://dortania.github.io/OpenCore-Post-Install/universal/pm.html
- https://github.com/acidanthera/OpenCorePkg/blob/1.0.8/Docs/Configuration.tex
- https://github.com/acidanthera/OpenCorePkg/tree/1.0.8/Docs/AcpiSamples/Source
- https://github.com/acidanthera/MaciASL/blob/master/MaciASL/iASL.m
- https://github.com/acidanthera/NVMeFix
- https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.IntelHD.en.md
- https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.Radeon.en.md
- https://github.com/acidanthera/AppleALC/blob/master/Resources/ALC235/Info.plist
- https://dortania.github.io/Wireless-Buyers-Guide/Kext.html
- https://www.insanelymac.com/forum/topic/347252-success-amd-radeon-pro-wx-4100-4gb-in-big-sur/

Có tìm các báo cáo P330/M920x và WX4100 để tham khảo, nhưng không chép nguyên EFI của người khác. Tonymacx86 không truy cập được nội dung liên quan trong phiên này; **không ghi là đã xác minh patch từ Tonymac**. Ưu tiên cấu hình/dump máy thật và tài liệu đúng phiên bản khi nguồn khác nhau.

## 13. Nhật ký bổ sung sau khi cài — chủ máy/AI tiếp theo ghi tiếp

Chưa có kết quả sau cài tại thời điểm tạo hồ sơ. Cập nhật 30/11/2026: chủ máy xác nhận boot loop sau khi cài và đã boot vào macOS thành công sau khi đổi `Misc/Security/SecureBootModel` từ `Default` sang `Disabled`. Các kiểm thử khác chưa được xác nhận. Mỗi lần thay đổi hãy ghi theo mẫu, không sửa lịch sử thành kết quả giả:

```text
Ngày giờ:
macOS version/build:
BIOS version và thay đổi nếu có:
EFI boot từ đâu; cách xác nhận:
Config/map USB đang dùng:
Triệu chứng và cách tái hiện:
Ảnh/log/panic liên quan (đã che định danh):
File/khóa thay đổi, giá trị trước -> sau:
Lý do:
Kiểm tra tĩnh:
Kết quả boot/thử thực tế:
Cách quay lui:
Việc chưa kiểm tra:
```

Lời nhắn có thể gửi AI tiếp theo:

> Đọc README-AI-HANDOFF.md và README-VI.md trước. Đây là EFInew cho P330/i7-8700/WX4100, target ban đầu Big Sur. Hãy đối chiếu EFI thực tế tôi đang boot, phân biệt kiểm tra tĩnh với kết quả runtime; ưu tiên hoàn thiện USB map khi xử lý sleep/BT/USB 3. Tôi sẽ cung cấp phiên bản OS, triệu chứng và log hiện tại. Đừng thay toàn bộ EFI hoặc hạ SIP khi chưa có căn cứ.

## 14. Yêu cầu bắt buộc: giữ dual boot Windows/macOS qua OpenCore

Chủ máy xác nhận sau khi nhận bộ EFI: **đang dùng Windows và macOS qua OpenCore, phải giữ các thành phần Windows**. Đây là ràng buộc khi sửa lỗi/cập nhật tiếp theo, không phải yêu cầu chuyển sang macOS-only.

Đã kiểm tra trực tiếp ngày 27/11/2026:

- `EFI/Microsoft` nguồn có **147 file**; `EFInew/EFI/Microsoft` cũng có **147 file**. Đối chiếu toàn bộ đường dẫn tương đối và SHA-256: **giống hoàn toàn**, không có khác biệt.
- Đã xác nhận có `Microsoft/Boot/bootmgfw.efi` và `Microsoft/Boot/BCD`. Không sửa BCD, không chạy bcdboot, không tạo lại bootloader Windows.
- Config thường và verbose đều giữ `ScanPolicy=0`, `ShowPicker=True`, `RequestBootVarRouting=True`, `CustomSMBIOSGuid=True` và `UpdateSMBIOSMode=Custom`. Các giá trị này trùng nguồn. `HideAuxiliary=True` ở bộ mới; có thể nhấn Space để hiện menu phụ khi chẩn đoán.
- Không thêm entry Windows thủ công hoặc BlessOverride khi chưa có bằng chứng quét tự động lỗi. Chưa boot Windows qua EFInew để kiểm thử.

Khi triển khai hoặc sửa EFI, giữ nguyên thư mục Microsoft trên phân vùng EFI đang dùng và các entry/BCD hiện hữu. Không xóa cả ESP, không format ổ Windows, không thay BCD hoặc dựng lại Microsoft để xử lý một lỗi macOS. Nếu triển khai từng thành phần, chỉ cập nhật BOOT/OC đã kiểm tra; nếu chép cả thư mục EFI thì trước hết đối chiếu Microsoft **đang có trên ESP** vì Windows có thể đã cập nhật nó sau thời điểm sao chép bộ này.

`EFI/BOOT/BOOTx64.efi` trong bộ mới là OpenCore 1.0.8, chủ ý dùng làm entry point chung; nó không phải file Windows được giữ nguyên byte. File khởi động Windows được bảo toàn ở `EFI/Microsoft/Boot/bootmgfw.efi`. Phân biệt hai vai trò này, không thay BOOTx64 bằng bootmgfw chỉ để hiện lại Windows vì việc đó sẽ bỏ qua menu OpenCore.

Các SSDT mới dùng điều kiện Darwin cho các thay đổi macOS; không có patch rename ACPI toàn cục mới. Tuy vậy, kiểm tra tĩnh và điều kiện Darwin không thay cho việc thử boot Windows. Sau triển khai cần thử cả hai hệ điều hành từ cùng menu OpenCore trước khi coi dual boot đã đạt.
