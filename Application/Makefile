.PHONY: all clean build_clean

all: Dopamine.ipa

Dopamine.ipa: build/Build/Products/Debug-iphoneos/Dopamine.app
	@echo Building aksgate module bundle
	rm -rf build/Build/Products/Debug-iphoneos/Dopamine.app/Frameworks/aksgate.framework
	mkdir -p build/Build/Products/Debug-iphoneos/Dopamine.app/Frameworks/aksgate.framework
	mkdir -p build/aksgate-include
	ln -sfn "$(CURDIR)/../BaseBin/libjailbreak/src" build/aksgate-include/libjailbreak
	xcrun clang -arch arm64 -isysroot "$$(xcrun --sdk iphoneos --show-sdk-path)" -miphoneos-version-min=15.0 \
		-dynamiclib -fobjc-arc -O2 \
		-I"$(CURDIR)/build/aksgate-include" \
		-framework Foundation -framework IOKit \
		-Wl,-undefined,dynamic_lookup \
		-o build/Build/Products/Debug-iphoneos/Dopamine.app/Frameworks/aksgate.framework/aksgate \
		Dopamine/Exploits/aksgate/aksgate.m
	cp Dopamine/Exploits/aksgate/Info.plist build/Build/Products/Debug-iphoneos/Dopamine.app/Frameworks/aksgate.framework/Info.plist
	ldid -S build/Build/Products/Debug-iphoneos/Dopamine.app/Frameworks/aksgate.framework/aksgate
	@echo Ad-Hoc signing Dopamine
	xattr -rc build/Build/Products/Debug-iphoneos/Dopamine.app
	ldid -SDopamine/Dopamine.entitlements build/Build/Products/Debug-iphoneos/Dopamine.app/Dopamine
	ldid -s build/Build/Products/Debug-iphoneos/Dopamine.app
	rm -rf Payload Dopamine.ipa
	mkdir Payload
	cp -r build/Build/Products/Debug-iphoneos/Dopamine.app Payload/Dopamine.app
	zip -Ar Dopamine.ipa Payload
	rm -rf Payload
	rm -rf Dopamine.tipa
	cp Dopamine.ipa Dopamine.tipa

ifeq ($(NIGHTLY), 1)
build/Build/Products/Debug-iphoneos/Dopamine.app: FORCE
	xcodebuild -scheme Dopamine -derivedDataPath build -destination 'generic/platform=iOS' CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO GCC_PREPROCESSOR_DEFINITIONS='NIGHTLY=1 COMMIT_HASH=\"$(COMMIT_HASH)\"'
else
build/Build/Products/Debug-iphoneos/Dopamine.app: FORCE
	xcodebuild -scheme Dopamine -derivedDataPath build -destination 'generic/platform=iOS' CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO
endif

clean:
	rm -rf build Payload Dopamine.ipa Dopamine.tipa

build_clean:
	rm -rf Payload build

FORCE: ;