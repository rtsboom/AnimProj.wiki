## 1. Win32, D3D11 랜더링 환경(프레임워크) 구축 
[마이크로소프트 그래픽스 샘플](https://github.com/microsoft/DirectX-Graphics-Samples/tree/master/Samples/Desktop/D3D12HelloWorld) 참고하여 작성하였습니다.  

## 2. ASF, AMC 파일 기반 랜더링 및 애니메이션
ASF 파일은 본(뼈)의 방향과 길이와 회전 정보를 제공합니다.  
주의할 점은, 방향과 회전 정보가 전역좌표계를 기준으로 합니다.  
또한 위치(Translation) 정보가 따로 없어서(root만 제공), 방향과 길이 정보를 활용하여 위치 정보를 계산해야 합니다.  

## 3. 양자화(Quantization)
128bit FLOAT4 벡터를 48bit 로 압축합니다.  
1. FLOAT4 벡터를 정규화(Normalize) 합니다. (혹은 정규화 되어있다고 가정합니다.)
2. 정규화된 벡터의 가장 큰 원소를 제외합니다.  
3. 벡터의 가장 큰 원소을 제외한 나머지 원소들의 합은 $1\over\sqrt{2}$ 보다 작거나 같습니다.
4. 따라서 어떤 원소의 범위는 $-1\over\sqrt{2} <= X <= $1\over\sqrt{2}$$ 




