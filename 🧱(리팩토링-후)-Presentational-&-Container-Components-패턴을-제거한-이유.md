## 목차

- [개요](#개요)
- [기존 코드의 문제점](#기존-코드의-문제점)
- [코드 리팩토링 결과](#코드-리팩토링-결과)
- [참고 자료](#참고-자료)

<br />

## 개요

이 글에서는 코드 리팩토링을 통해 Presentational & Container Components 패턴을 제거한 이유에 대해 설명합니다.

<br />

## 기존 코드의 문제점

기존의 프로덕션 코드는 다음과 같이 **Presentational & Container Components 패턴**을 적용하였습니다.

```typescript
"use client";

import PlaceModal from "@/components/informations/write/PlaceModal";
import { useEffect, useState } from "react";
import { useFormContext } from "react-hook-form";
import { useDebouncedCallback } from "use-debounce";

interface Props {
  closeModal: () => void;
}

const PlaceModalContainer = ({ closeModal }: Props) => {
  const formContext = useFormContext();
  const [isCustom, setIsCustom] = useState<boolean>(false);

  // 장소 검색 객체 (place search)
  const [ps, setPs] = useState<any>();

  // 주소-좌표 변환 객체
  const [geocoder, setGeocoder] = useState<any>();

  // 장소 검색으로 얻어진 장소 목록
  const [placeInfos, setPlaceInfos] = useState<
    {
      place_name: string;
      address_name: string;
      id: string;
      x: string;
      y: string;
    }[]
  >();

  // 주소 검색으로 얻어진 주소 목록
  const [addressInfos, setAddressInfos] = useState<
    {
      address_name: string;
      x: string;
      y: string;
    }[]
  >();

  const handleLocationSearch = useDebouncedCallback((search: string) => {
    // 키워드로 장소를 검색합니다.
    ps.keywordSearch(search, (result: any, status: any) => {
      // 정상적으로 검색이 완료됐으면
      if (status === window.kakao.maps.services.Status.OK) {
        setPlaceInfos(result);
      }
    });
  }, 300);

  const handleAddressSearch = useDebouncedCallback((search: string) => {
    // 주소로 좌표를 검색합니다.
    geocoder.addressSearch(search, (result: any, status: any) => {
      // 정상적으로 검색이 완료됐으면
      if (status === window.kakao.maps.services.Status.OK) {
        setAddressInfos(
          result.filter(
            (data: { address_name: string; x: string; y: string }) =>
              data.address_name.split(" ")[1] !== undefined,
          ),
        );
      }
    });
  }, 300);

  const onResetPlace = () => {
    formContext.setValue("province", "");
    formContext.setValue("city", "");
    formContext.setValue("informationAddress", "");
    formContext.setValue("placeId", "");
    formContext.setValue("placeXAxis", "");
    formContext.setValue("placeYAxis", "");
    formContext.setValue("placeName", "");
    formContext.trigger("placeName");
    closeModal();
  };

  const onChangePlace = (placeInfo: {
    place_name: string;
    address_name: string;
    id: string;
    x: string;
    y: string;
  }) => {
    const temp = placeInfo.address_name.split(" ");
    formContext.setValue("province", temp[0].slice(0, 2) ?? "");
    formContext.setValue(
      "city",
      temp[0].slice(0, 2) === "세종" ? "세종" : temp[1] ?? "",
    );
    formContext.setValue("informationAddress", placeInfo.address_name);
    formContext.setValue("placeId", placeInfo.id);
    formContext.setValue("placeXAxis", placeInfo.x);
    formContext.setValue("placeYAxis", placeInfo.y);
    formContext.setValue("placeName", placeInfo.place_name);
    formContext.trigger("placeName");
    closeModal();
  };

  const onChangeAddress = (addressInfo: {
    address_name: string;
    x: string;
    y: string;
  }) => {
    const temp = addressInfo.address_name.split(" ");
    formContext.setValue("province", temp[0].slice(0, 2) ?? "");
    formContext.setValue(
      "city",
      temp[0].slice(0, 2) === "세종" ? "세종" : temp[1] ?? "",
    );
    formContext.setValue("informationAddress", addressInfo.address_name);
    formContext.setValue("placeXAxis", addressInfo.x);
    formContext.setValue("placeYAxis", addressInfo.y);
    formContext.setValue("placeId", "0");
    formContext.watch();
  };

  const onChangeCustomPlaceName = (placeName: string) => {
    formContext.setValue("placeName", placeName);
    formContext.trigger("placeName");
  };

  const onClick = (isCustom: boolean) => {
    setIsCustom(isCustom);
  };

  useEffect(() => {
    if (window.kakao) {
      window.kakao.maps.load(() => {
        // 장소 검색 객체 생성
        setPs(new window.kakao.maps.services.Places());

        // 주소-좌표 변환 객체 생성
        setGeocoder(new window.kakao.maps.services.Geocoder());
      });
    }
  }, []);

  return (
    <PlaceModal
      placeInfos={placeInfos}
      addressInfos={addressInfos}
      handleLocationSearch={handleLocationSearch}
      handleAddressSearch={handleAddressSearch}
      isCustom={isCustom}
      canTypePlaceName={formContext.getValues("placeId") === "0"}
      canRegister={
        formContext.getValues("informationAddress") !== "" &&
        formContext.getValues("placeName") !== ""
      }
      onClick={onClick}
      onResetPlace={onResetPlace}
      onChangePlace={onChangePlace}
      onChangeAddress={onChangeAddress}
      onChangeCustomPlaceName={onChangeCustomPlaceName}
      closeModal={closeModal}
    />
  );
};

export default PlaceModalContainer;
```

```typescript
import { useFormContext } from "react-hook-form";
import { MdClose } from "react-icons/md";
import { TiLocation } from "react-icons/ti";
import { DebouncedState } from "use-debounce";

interface Props {
  placeInfos?: {
    place_name: string;
    address_name: string;
    id: string;
    x: string;
    y: string;
  }[];
  addressInfos?: {
    address_name: string;
    x: string;
    y: string;
  }[];
  handleLocationSearch: DebouncedState<(search: string) => void>;
  handleAddressSearch: DebouncedState<(search: string) => void>;
  isCustom: boolean;
  canTypePlaceName: boolean;
  canRegister: boolean;
  onClick: (isCustom: boolean) => void;
  onResetPlace: () => void;
  onChangePlace: (value: {
    place_name: string;
    address_name: string;
    id: string;
    x: string;
    y: string;
  }) => void;
  onChangeAddress: (value: {
    address_name: string;
    x: string;
    y: string;
  }) => void;
  onChangeCustomPlaceName: (placeName: string) => void;
  closeModal: () => void;
}

const PlaceModal = ({
  placeInfos,
  addressInfos,
  handleLocationSearch,
  handleAddressSearch,
  isCustom,
  canTypePlaceName,
  canRegister,
  onClick,
  onResetPlace,
  onChangePlace,
  onChangeAddress,
  onChangeCustomPlaceName,
  closeModal,
}: Props) => {
  const formContext = useFormContext();

  return (
    <div className="fixed left-0 top-0 z-50 flex h-full w-full items-center justify-center bg-black/25">
      <div className="flex h-fit max-h-[calc(100%_-_48px)] w-[39.75rem] flex-col overflow-y-scroll rounded-xl bg-white p-6 max-[744px]:w-[calc(100%_-_48px)]">
        <div className="flex flex-row items-center justify-end">
          <MdClose
            className="cursor-pointer text-gray2 hover:text-main"
            size={"2.5rem"}
            onClick={onResetPlace}
          />
        </div>
        <div className="flex flex-col gap-8 px-5">
          <div className="flex flex-col gap-2">
            <h3 className="text-lg font-medium text-black">장소 선택</h3>
            <div className="flex h-11 flex-row items-center border-[0.0625rem] text-sm">
              <button
                className={`h-11 flex-[50%] ${isCustom ? "text-gray1" : "bg-main text-white"}`}
                type="button"
                onClick={() => onClick(false)}
              >
                검색으로 찾기
              </button>
              <button
                className={`h-11 flex-[50%] ${isCustom ? "bg-main text-white" : "text-gray1"}`}
                type="button"
                onClick={() => onClick(true)}
              >
                직접 장소 입력하기
              </button>
            </div>
          </div>
          <div
            className={`${isCustom ? "hidden" : ""} flex w-full flex-col gap-2`}
          >
            <h3 className="text-lg font-medium text-black">장소 검색하기</h3>
            <div className="flex h-80 flex-col rounded-3xl border-b-[0.0625rem] border-l-[0.0625rem] border-r-[0.0625rem]">
              <input
                className="h-[3.3125rem] rounded-[21px] border-[0.0625rem] bg-transparent bg-search-icon bg-[length:1rem] bg-[left_1rem_center] bg-no-repeat pl-10 pr-6 text-sm outline-none hover:border-main focus:border-main max-[480px]:w-full"
                type="text"
                autoComplete="off"
                name="location"
                placeholder="장소명을 입력하세요. (Ex. 테라로사 포스코센터점)"
                onChange={(e) => handleLocationSearch(e.target.value)}
              />
              <div className="flex h-64 flex-col items-start gap-2 overflow-y-auto px-6 py-4">
                {placeInfos?.map((placeInfo, index) => (
                  <button
                    key={index}
                    className="flex w-full flex-col gap-1 hover:bg-gray-100"
                    type="button"
                    onClick={() => onChangePlace(placeInfo)}
                  >
                    <div className="flex flex-row items-center gap-2 text-sm text-black">
                      <TiLocation />
                      {placeInfo.place_name}
                    </div>
                    <span className="text-xs text-gray1">
                      {placeInfo.address_name}
                    </span>
                  </button>
                ))}
              </div>
            </div>
          </div>
          <div
            className={`${isCustom ? "" : "hidden"} flex w-full flex-col gap-2`}
          >
            <h3 className="text-lg font-medium text-black">도로명주소 찾기</h3>
            <div
              className={`${canTypePlaceName ? "h-fit" : "h-80 border-b-[0.0625rem] border-l-[0.0625rem] border-r-[0.0625rem]"} flex flex-col rounded-3xl`}
            >
              <input
                className={`${canTypePlaceName ? "bg-gray-100/25" : ""} h-[3.3125rem] rounded-[21px] border-[0.0625rem] bg-search-icon bg-[length:1rem] bg-[left_1rem_center] bg-no-repeat pl-10 pr-6 text-sm outline-none hover:border-main focus:border-main max-[480px]:w-full`}
                type="text"
                autoComplete="off"
                {...formContext.register("informationAddress")}
                placeholder="도로명주소를 입력하세요. (Ex. 용산구 청파로)"
                onChange={(e) => handleAddressSearch(e.target.value)}
                disabled={canTypePlaceName}
              />
              <div
                className={`${canTypePlaceName ? "hidden" : ""} flex h-64 flex-col items-start gap-2 overflow-y-auto px-6 py-4`}
              >
                {addressInfos?.map((addressInfo, index) => (
                  <button
                    key={index}
                    className="flex w-full flex-col gap-1 hover:bg-gray-100"
                    type="button"
                    onClick={() => onChangeAddress(addressInfo)}
                  >
                    <div className="flex flex-row items-center gap-2 text-sm text-black">
                      <TiLocation />
                      {addressInfo.address_name}
                    </div>
                  </button>
                ))}
              </div>
            </div>
            <div
              className={`${canTypePlaceName ? "" : "hidden"} flex flex-row items-center justify-between gap-2`}
            >
              <input
                className="h-[3.3125rem] w-96 rounded-[21px] border-[0.0625rem] bg-transparent bg-search-icon bg-[length:1rem] bg-[left_1rem_center] bg-no-repeat pl-10 pr-6 text-sm outline-none hover:border-main focus:border-main max-[480px]:w-full"
                type="text"
                autoComplete="off"
                name="location"
                placeholder="장소명을 입력하세요."
                onChange={(e) => onChangeCustomPlaceName(e.target.value)}
              />
              <button
                className={`h-[3.3125rem] w-40 rounded-full bg-main text-[0.9375rem] text-white hover:scale-105 ${canRegister ? "" : "hidden"}`}
                type="button"
                onClick={() => closeModal()}
              >
                적용하기
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default PlaceModal;
```

Presentational & Container Components 패턴을 사용한 이유는 UI와 비즈니스 로직을 분리하여 UI 구성 요소의 재사용성을 높히기 위함이었습니다. 하지만 위의 예시를 보면 알 수 있듯이 <b>props로 넘겨야 하는 데이터가 너무 많을 경우 오히려 가독성을 해치는 문제</b>가 발생하였습니다. 또한 비즈니스 로직이 단순할 경우 오히려 불필요하게 컴포넌트 수만 늘어나게 되어 <b>props drilling 문제</b>가 발생할 가능성이 높았습니다. 이와 같은 문제점을 해결하고자 기존의 패턴을 제거하고 비즈니스 로직을 커스텀 훅으로 관리하도록 코드 리팩토링을 진행하기로 결정하였습니다.

<br />

## 코드 리팩토링 결과

위의 예시에 대해 코드 리팩토링을 진행한 결과는 다음과 같습니다.

```typescript
"use client";

import { usePlaceModal } from "@/hooks/information/common/usePlaceModal";
import { MdClose } from "react-icons/md";
import { TiLocation } from "react-icons/ti";

interface PlaceModalProps {
  closeModal: () => void;
}

const PlaceModal = ({ closeModal }: PlaceModalProps) => {
  const {
    formContext,
    placeInfos,
    addressInfos,
    isCustom,
    canTypePlaceName,
    canRegister,
    setIsCustom,
    handleLocationSearch,
    handleAddressSearch,
    handlePlaceReset,
    handlePlaceChange,
    handleAddressChange,
    handleCustomPlaceNameChange,
  } = usePlaceModal(closeModal);

  return (
    <div className="fixed left-0 top-0 z-50 flex h-full w-full items-center justify-center bg-black/25">
      <div className="flex h-fit max-h-[calc(100%_-_48px)] w-[39.75rem] flex-col overflow-y-scroll rounded-xl bg-white p-6 max-[744px]:w-[calc(100%_-_48px)]">
        <div className="flex flex-row items-center justify-end">
          <MdClose
            className="cursor-pointer text-gray2 hover:text-main"
            size={"2.5rem"}
            onClick={handlePlaceReset}
          />
        </div>
        <div className="flex flex-col gap-8 px-5">
          <div className="flex flex-col gap-2">
            <h3 className="text-lg font-medium text-black">장소 선택</h3>
            <div className="flex h-11 flex-row items-center border-[0.0625rem] text-sm">
              <button
                className={`h-11 flex-[50%] ${isCustom ? "text-gray1" : "bg-main text-white"}`}
                type="button"
                onClick={() => setIsCustom(false)}
              >
                검색으로 찾기
              </button>
              <button
                className={`h-11 flex-[50%] ${isCustom ? "bg-main text-white" : "text-gray1"}`}
                type="button"
                onClick={() => setIsCustom(true)}
              >
                직접 장소 입력하기
              </button>
            </div>
          </div>
          <div
            className={`${isCustom ? "hidden" : ""} flex w-full flex-col gap-2`}
          >
            <h3 className="text-lg font-medium text-black">장소 검색하기</h3>
            <div className="flex h-80 flex-col rounded-3xl border-b-[0.0625rem] border-l-[0.0625rem] border-r-[0.0625rem]">
              <input
                className="h-[3.3125rem] rounded-[21px] border-[0.0625rem] bg-transparent bg-search-icon bg-[length:1rem] bg-[left_1rem_center] bg-no-repeat pl-10 pr-6 text-sm outline-none hover:border-main focus:border-main max-[480px]:w-full"
                type="text"
                autoComplete="off"
                name="location"
                placeholder="장소명을 입력하세요. (Ex. 테라로사 포스코센터점)"
                onChange={(e) => handleLocationSearch(e.target.value)}
              />
              <div className="flex h-64 flex-col items-start gap-2 overflow-y-auto px-6 py-4">
                {placeInfos?.map((placeInfo, index) => (
                  <button
                    key={index}
                    className="flex w-full flex-col gap-1 hover:bg-gray-100"
                    type="button"
                    onClick={() => handlePlaceChange(placeInfo)}
                  >
                    <div className="flex flex-row items-center gap-2 text-sm text-black">
                      <TiLocation />
                      {placeInfo.place_name}
                    </div>
                    <span className="text-xs text-gray1">
                      {placeInfo.address_name}
                    </span>
                  </button>
                ))}
              </div>
            </div>
          </div>
          <div
            className={`${isCustom ? "" : "hidden"} flex w-full flex-col gap-2`}
          >
            <h3 className="text-lg font-medium text-black">도로명주소 찾기</h3>
            <div
              className={`${canTypePlaceName ? "h-fit" : "h-80 border-b-[0.0625rem] border-l-[0.0625rem] border-r-[0.0625rem]"} flex flex-col rounded-3xl`}
            >
              <input
                className={`${canTypePlaceName ? "bg-gray-100/25" : ""} h-[3.3125rem] rounded-[21px] border-[0.0625rem] bg-search-icon bg-[length:1rem] bg-[left_1rem_center] bg-no-repeat pl-10 pr-6 text-sm outline-none hover:border-main focus:border-main max-[480px]:w-full`}
                type="text"
                autoComplete="off"
                {...formContext.register("informationAddress")}
                placeholder="도로명주소를 입력하세요. (Ex. 용산구 청파로)"
                onChange={(e) => handleAddressSearch(e.target.value)}
                disabled={canTypePlaceName}
              />
              <div
                className={`${canTypePlaceName ? "hidden" : ""} flex h-64 flex-col items-start gap-2 overflow-y-auto px-6 py-4`}
              >
                {addressInfos?.map((addressInfo, index) => (
                  <button
                    key={index}
                    className="flex w-full flex-col gap-1 hover:bg-gray-100"
                    type="button"
                    onClick={() => handleAddressChange(addressInfo)}
                  >
                    <div className="flex flex-row items-center gap-2 text-sm text-black">
                      <TiLocation />
                      {addressInfo.address_name}
                    </div>
                  </button>
                ))}
              </div>
            </div>
            <div
              className={`${canTypePlaceName ? "" : "hidden"} flex flex-row items-center justify-between gap-2`}
            >
              <input
                className="h-[3.3125rem] w-96 rounded-[21px] border-[0.0625rem] bg-transparent bg-search-icon bg-[length:1rem] bg-[left_1rem_center] bg-no-repeat pl-10 pr-6 text-sm outline-none hover:border-main focus:border-main max-[480px]:w-full"
                type="text"
                autoComplete="off"
                name="location"
                placeholder="장소명을 입력하세요."
                onChange={(e) => handleCustomPlaceNameChange(e.target.value)}
              />
              <button
                className={`h-[3.3125rem] w-40 rounded-full bg-main text-[0.9375rem] text-white hover:scale-105 ${canRegister ? "" : "hidden"}`}
                type="button"
                onClick={() => closeModal()}
              >
                적용하기
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default PlaceModal;
```

비즈니스 로직을 커스텀 훅으로 관리하면서 너무 많이 props를 전달해야 하는 문제를 해결할 수 있었습니다.

<br />

## 참고 자료

- <a href="https://patterns-dev-kr.github.io/design-patterns/container-presentational-pattern/" target="_blank">Container/Presentational 패턴</a>