# In this tutorial, we are going to describe the files of settings
## Exist 5 (five) files: network, physicalLayer, simulation, traffic and others
### Sintax of file network
{<br/>
"guardBand":value,<br/>
"bvtSpectralAmplitude":value,<br/>
"modulations":[{"name":"value","M":value,"maxRange":value,"SNR":value}],<br/>
"nodes": [{"name":"value","transmitters":value,"receivers":value,"regenerators":value}],<br/>
"links": [{"source":"value","destination":"value","size":value,"slots":value,"spectrum":value}]<br/>
}
### Sintax of file pyshicalLayer
{<br/>
"activeQoT":boolean,<br/>
"activeQoTForOther":boolean,<br/>
"activeASE":boolean,<br/>
"activeNLI":boolean,<br/>
"rateOfFEC":value,<br/>
"typeOfTestQoT":value,<br/>
"power":value,<br/>
"spanLength":value,<br/>
"fiberLoss":value,<br/>
"fiberNonlinearity":value,<br/>
"fiberDispersion":value,<br/>
"centerFrequency":value,<br/>
"constantOfPlanck":value,<br/>
"noiseFigureOfOpticalAmplifier":value,<br/>
"powerSaturationOfOpticalAmplifier":value,<br/>
"noiseFactorModelParameterA1":value,<br/>
"noiseFactorModelParameterA2":value,<br/>
"typeOfAmplifierGain":value,<br/>
"amplificationFrequency":value,<br/>
"switchInsertionLoss":value,<br/>
"fixedPowerSpectralDensity":boolean,<br/>
"referenceBandwidthForPowerSpectralDensity":value,<br/>
"polarizationModes":value<br/>
}
### Sintax of file simulation
{<br/>
"networkType":value,<br/>
"rmlsaType":value,<br/>
"threads":value,<br/>
"requests":value,<br/>
"loadPoints":value,<br/>
"replications":value,<br/>
"grooming":"string",<br/>
"routing":"string",<br/>
"spectrumAssignment":"string",<br/>
"integratedRmlsa":"string",<br/>
"modulationSelection":"string",<br/>
"regeneratorAssignment":string,<br/>
"activeMetrics":{<br/>
        "BlockingProbability":boolean,<br/>
 	 "BandwidthBlockingProbability":boolean,<br/>
 	 "SpectrumUtilization":boolean,<br/>
 	 "SpectrumSizeStatistics":boolean,<br/>
 	 "ExternalFragmentation":boolean,<br/>
 	 "RelativeFragmentation":boolean,<br/>
 	 "TransmittersReceiversRegeneratorsUtilization":boolean,<br/>
	 "ModulationUtilization":boolean,<br/>
 	 "ConsumedEnergy":boolean,<br/>
        "GroomingStatistics":boolean<br/>
}}
### Sintax of file traffic
{<br/>
"requestGenerators":<br/>
[{"source":"value","destination":"value","arrivalRate":value,"arrivalRateIncrease":value,"holdRate":value,"bandwidth":value}]<br/>
}
### Sintax of file others
{<br/>
"variables":{"value":"value"}<br/>
}