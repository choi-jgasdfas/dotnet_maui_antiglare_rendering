# Mobile Contrast Enhancement Based on .NET MAUI Using Fuzzy Control
> **퍼지 제어 기법을 이용한 .NET 9 MAUI 기반 실시간 모바일 명암 대비 향상 및 안티글레어 렌더링 시스템**

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)
![MAUI](https://img.shields.io/badge/.NET_MAUI-Android-512BD4)
![SkiaSharp](https://img.shields.io/badge/Rendering-SkiaSharp-blue)
![CameraX](https://img.shields.io/badge/Camera-Android_CameraX-3DDC84?logo=android)

## 프로젝트 개요 (Overview)
본 프로젝트는 **원본 데이터의 무결성(Data Integrity)을 보존**하면서 모바일 카메라 및 정지 영상의 명암 대비와 가독성을 실시간으로 향상시키는 **.NET 9 MAUI 기반 Android 애플리케이션**입니다.

* **생성형 AI의 환각(Hallucination) 배제:** 영수증, 신분증, 계약서 등 법적 증거 능력이 요구되는 문서 촬영 시 임의의 픽셀을 생성·변형하는 딥러닝(SRGAN 등) 대신, 수학적이고 확정적인(Deterministic) 색상 행렬 연산만을 수행합니다.
* **네이티브 라이브러리 의존성 최소화:** Android 15+의 16KB 메모리 페이지 크기 호환성 이슈를 회피하고 배포 용량을 줄이기 위해 OpenCV 등 외부 C/C++ NDK 의존성을 제거하고, 순수 `.NET MAUI`와 `SkiaSharp` 파이프라인으로 구현했습니다.
* **경량 실시간 처리:** 전체 픽셀 순회( $O(W \times H)$ ) 대신 **10×10 그리드 샘플링**과 **퍼지 소속도 제어**, 지수 이동 평균(EMA)을 결합하여 모바일 환경에서도 프레임 드랍 없는 실시간 렌더링을 지원합니다.

---

## 주요 기능 (Key Features)
1. **실시간 카메라 자동 보정 모드 (Real-time Auto Mode)**
   * CameraX YUV 프레임을 백그라운드 스레드에서 비동기 수집 및 인메모리 처리
   * 10×10 그리드 샘플링 기반 평균 휘도($L_{avg}$) 및 암부($Y \le 90$)·하이라이트($Y \ge 225$) 비율 산출
   * 3단계 퍼지 소속 함수(어두움·정상·밝음) 추론 및 EMA 평활화($\alpha = 0.2$)를 통한 조명 급변 시 깜빡임 방지
   * 프레임 처리 시간 기반 동적 렌더링 스케일링(Dynamic Rendering Scaling)
2. **카메라 수동 모드 & 갤러리 보정 모드 (Manual & Gallery Mode)**
   * 사용자 슬라이더 강도($I_{current}$) 조절에 따른 실시간 4×5 색상 행렬(Color Matrix) 렌더링
   * 보정 강도 1.0 미만 시 **White Pivot 알고리즘**을 적용하여 흰색 문서 배경은 유지하면서 빛 반사(Glare) 억제 및 텍스트 윤곽 대비 강화
3. **퍼지 규칙 시험 모드 (Gallery Fuzzy Test Mode)**
   * 정지 영상 대상 퍼지 규칙 출력값(R1, R2, R3) 변경에 따른 보정 강도 및 화질 변화 비교 실험 지원

---

## 시스템 아키텍처 (System Architecture)

```text
[Android CameraX (YUV)] 
        │ (Background Thread / 1x1 NativeCameraView)
        ▼
[NV21 Wrapping & In-Memory JPEG/SKBitmap Decoding] ──▶ 디스크 I/O 병목 차단
        │
        ▼
[10×10 Grid Fast Sampling] ──▶ 평균 휘도(L_avg), 암부 비율(r_D), 명부 비율(r_H) 추출
        │
        ▼
[Fuzzy Inference Engine] ──▶ 소속도(μ_D, μ_N, μ_B) 계산 및 목표 배율(G_target) 도출
        │
        ▼
[EMA Smoothing Filter] ──▶ G_current(t) = 0.8 * G_current(t-1) + 0.2 * G_target(t)
        │
        ▼
[SkiaSharp ColorMatrix Rendering] ──▶ UI 캔버스 실시간 출력 (Auto / White Pivot)

[.NET-MAUI-repot]([URL]https://github.com/choi-jgasdfas/dotnet_maui_antiglare_rendering/blob/main/dotnet_maui_antiglare_rendering_report.pdf)
