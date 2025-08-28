Generate WDM signals

## Summary

SImply generate 1~x WDM signals with certain freq gap.

### Function Call

```
function [sigTxWDM, symbTxWDM, paramTx] = tx(paramTx)
```

### Transmission Parameters

Ts & Fs → Time for symbol & Freq for sampling per second

```
% Transmitter parameters
Ts = 1/paramTx.Rs;			% symbol period [s]
Fs = 1/(Ts/paramTx.SpS);	% sampling freq [samples/s]
```

### Power allocate

The power for each channel is stored in ==*paramTxPch_dBm*==.

Convert the power in dBm to Joule.

```
%% Power for each channel

if length(paramTx.Pch_dBm)~=1
    % if the power is a vector
    if length(paramTx.Pch_dBm) ~= paramTx.Nch
        error('list length of power per channel does not match number of channels.');
    end
    Pch = 10 .^ (paramTx.Pch_dBm / 10) * 1e-3;
else
    Pch = 10 .^ (paramTx.Pch_dBm / 10) * 1e-3;
    Pch = Pch * ones(1, paramTx.Nch);
end
```

Record time for each sample and store the time in ==t==.

```
%% Time array

numSymbols = paramTx.Nbits / log2(paramTx.M);
numSamples = numSymbols * paramTx.SpS;
t = 0 : (numSamples - 1);
```

### Signal array

Take the length of ==[modes,t]== as the length of signal (stored as ==sigTxWDM==)

```
%% Allocate array

sigTxWDM = zeros(length(t), paramTx.Nmodes, 'like', 1i);

numSymbols = length(t) / paramTx.SpS;
symbTxWDM = zeros(numSymbols, paramTx.Nmodes, paramTx.Nch, 'like', 1i);

Psig = 0;
```

### Constellation Symbols

```
%% Constellation symbols info
const = grayMapping(paramTx.M,paramTx.constType);
Es = mean(abs(const).^2);
```

==Es== as the average energy of all symbol.

### Pulse Shaping Filter

- nrz
- rrc

或许是用来为脉冲塑形

### Generating the signal

Generate signal for each channel

```
for indCh = 1:paramTx.Nch
```

Display the process

```
    if paramTx.prgsBar
        progress = indCh / paramTx.Nch * 100;
        fprintf('Progress: %.2f%%\n', progress);
    end
    fc_THz = (paramTx.Fc + freqGrid(indCh)) / 1e12;
    fprintf('channel %d\t fc : %.4f THz\n', indCh, fc_THz);
```

Allocate power for each mode in each channel and display process

```
    for indMode = 1:paramTx.Nmodes
    Pch_dBm = 10 * log10((Pch(indCh) / paramTx.Nmodes) / 1e-3);
    fprintf('  mode #%d\t power: %.2f dBm\n', indMode, Pch_dBm);
```

Generate bit Sequence

```
    % random bit sequence
    bitsTx = randi([0, 1], 1, paramTx.Nbits);
    bits(:,indMode) = bitsTx;
```

Map sequence to the constellation symbols

```
    % map bits to constellation symbols
    symbTx = modulateGray(bitsTx, paramTx.M, paramTx.constType);
    symbTx(symbTx==0) = 0.01;

    % normalize energy to 1
    symbTx = symbTx / sqrt(Es);
    
    % Store the symbols
    symbTxWDM(:, indMode, indCh) = symbTx;
```

![QAM signal](D:\DTU\OFC\GP\Figure\filter\QAM signal.svg)

<img src="D:\DTU\OFC\GP\Figure\filter\original signal in real part.svg" alt="original signal in real part" style="zoom: 100%;" align="left"/>

<img src="D:\DTU\OFC\GP\Figure\filter\original signal in imaginary part.svg" alt="original signal in imaginary part" style="zoom:100%;"/>

### Filter

New things added, ==pulse shape== and ==modulation==

```
    % upsample
    symbolsUp = upsample(symbTx, paramTx.SpS);
```

![upsampling_real](D:\DTU\OFC\GP\Figure\filter\upsampling_real.svg)

    % pulse shaping
    sigTx = firFilter(pulse, symbolsUp);

![filtered vs upsample](D:\DTU\OFC\GP\Figure\filter\filtered vs upsample.svg)

```
% Optical Modulation
if indMode == 1  
    % Local Oscillators with Phase Noise
    phi_pn_lo = phaseNoise(paramTx.lw, length(sigTx), 1 / Fs);
    sigLO = exp(1j * phi_pn_lo);
end
```

### sigLO

An output of a laser (as the carrier) can be written as:



