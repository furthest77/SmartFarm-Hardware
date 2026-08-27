# SmartFarm Hardware Project

## Project Purpose

SmartFarm 시스템에서 사용하는 PCB와 회로를 관리한다.

주요 대상:

- Raspberry Pi Pico W / Pico 2 W 기반 노드
- Valve Node
- Sensor Node
- EC Sensor interface
- Solar / Battery power system

## EDA

Primary EDA tool:

- EasyEDA Pro

EasyEDA projects are stored under:

- easyeda/

## Design Principles

- Pico W GPIO는 3.3 V logic 기준으로 설계한다.
- 전원 입력 과도전압 및 역전압 보호를 고려한다.
- 배터리 및 태양광 전원 시스템은 전압 변동을 고려한다.
- PCB 수정 시 기존 동작 회로와의 호환성을 우선한다.
- 부품 변경 시 반드시 datasheet를 확인한다.
- 핀 번호와 net 연결을 추측하지 않는다.
- 회로 변경 전에 변경 이유와 영향을 설명한다.

## PCB

- Power trace는 예상 최대 전류에 맞게 설계한다.
- Decoupling capacitor는 IC 전원핀 근처에 배치한다.
- Analog sensor routing과 switching power routing의 간섭을 고려한다.
- GND return path를 확인한다.

## AI / Codex Rules

- 회로 또는 PCB를 수정하기 전에 현재 구조를 먼저 분석한다.
- 확실하지 않은 component pinout은 datasheet로 검증한다.
- EasyEDA 프로젝트의 대규모 변경 전에는 Git 상태를 확인한다.
- 자동 생성 파일이나 임시 파일은 Git에 포함하지 않는다.