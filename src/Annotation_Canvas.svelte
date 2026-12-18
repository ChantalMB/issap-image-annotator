<script>
import { onMount, onDestroy } from 'svelte';

import OpenSeadragon from 'openseadragon';
import Annotorious from '@recogito/annotorious-openseadragon';

import SelectorPack from '@recogito/annotorious-selector-pack';
import ShpLbl from '@recogito/annotorious-shape-labels';
import '@recogito/annotorious-openseadragon/dist/annotorious.min.css';

import { viewer, changingPicture, selectedID, infoStore, selectDisplay, selectedShape, fileList, setImg, showImg, shpStore, artiStore, ctxtStore, zoomIn, zoomOut, centreImg, rowCheck, jumpToImgPanel, rmImg} from './stores.js';

let anno;

let count = 0;

// img loading check --> timeout will stop the issue of "going to next context" where only the annotations change and not the pic
const IMAGE_LOAD_TIMEOUT_MS = 30000;
let loadTimer = null;
let expectedUrl = null;
let loadError = "";

// false while new img is loading --> stops shps drawn/edited on prev img from being saved to new ctxt
let imageReady = false;

// loading indicator stuff
const LOADING_INDICATOR_DELAY_MS = 250;
let loadingTimer = null;
let loading = false;
let loadingFile = "";

function stopLoadingIndicator() {
    clearTimeout(loadingTimer);
    loading = false;
}

function sourceUrl(source) {
    if (!source) return null;
    if (typeof source === "string") return source;
    return source.url || null;
}

// if OSD event belongs img waiting for aka ignores delayed events from imgs you have clicked past
function isCurrent(source) {
    const url = sourceUrl(source);
    return url === null || url === expectedUrl;
}

function filenameOf(url) {
    return url ? decodeURIComponent(url.split("/").pop()) : "(unknown)";
}

function startLoadWatch(url) {
    clearTimeout(loadTimer);
    expectedUrl = url;
    loadError = "";
    stopLoadingIndicator();
    loadingFile = filenameOf(url);
    loadingTimer = setTimeout(() => (loading = true), LOADING_INDICATOR_DELAY_MS);
    loadTimer = setTimeout(() => {
        loadError = "Image " + filenameOf(url) + " has not loaded after " +
            (IMAGE_LOAD_TIMEOUT_MS / 1000) + " seconds. The server may be slow or unreachable. " +
            "The picture shown may still be the previous image.";
        console.error("Image load timed out: " + url);
    }, IMAGE_LOAD_TIMEOUT_MS);
}

function attachLoadHandlers(v) {
    v.addHandler('open', function(event) {
        if (!isCurrent(event.source)) return;
        clearTimeout(loadTimer);
        stopLoadingIndicator();
        loadError = "";
        imageReady = true;
    });

    v.addHandler('open-failed', function(event) {
        if (!isCurrent(event.source)) return;
        clearTimeout(loadTimer);
        stopLoadingIndicator();
        const url = sourceUrl(event.source) || expectedUrl;
        loadError = "Image " + filenameOf(url) + " failed to load" +
            (event.message ? " (" + event.message + ")" : "") +
            ". Check that the file exists on the server at " + url +
            " with the exact same name, including upper/lower case. " +
            "The picture shown may still be the previous image.";
        console.error("Image failed to load: " + url, event);
    });
}

onDestroy(() => {
    clearTimeout(loadTimer);
    clearTimeout(loadingTimer);
});

onMount( async () => {
    if ($viewer !== undefined) {
        console.log("viewer init")
        $viewer.destroy()
        $viewer = null;
    }

    $viewer = OpenSeadragon({
        id: 'openseadragon',
        prefixUrl: "//openseadragon.github.io/openseadragon/images/",
        visibilityRatio: 1,
        constrainDuringPan: true,
        zoomInButton:   $zoomIn,
        zoomOutButton:  $zoomOut,
        homeButton:     $centreImg,
        tileSources: {
            type: 'image',
            url: $showImg,
        },
    });

    attachLoadHandlers($viewer);
    startLoadWatch($showImg);

    const config = {
        formatter: ShpLbl(),
        allowEmpty: true,
        disableEditor: true,
    }; 
    
    anno = Annotorious($viewer, config);

    new SelectorPack(anno, { 
        tools: ['polygon']
    });

    if (Object.keys($shpStore).indexOf($selectedID) !== -1) {
		for (let i = 0; i < Object.keys($shpStore[$selectedID]).length; i++) {
			anno.addAnnotation($shpStore[$selectedID][i]);
            count += 1;

		}
	}
    $jumpToImgPanel = false;

    initDrawing();

    console.log("SHOW IMG CANVAS")
    console.log($showImg)

});

$: if ($rmImg) {
    console.log("rmImg")
    anno.clearAnnotations();
    $rmImg = false;
}



function initDrawing() {
    let newId;
    anno.setDrawingTool('rect');

    anno.on('startSelection', function(point) {
        newId = 'arti_' + count;
        count += 1;
        
    });

	anno.on('createAnnotation', function(annotation, overrideId) {
        // overrideId(newId);
        // annotation.id = newId;
        // anno.addAnnotation(annotation);
        onCreate();

    });

    anno.on('createSelection', async function(selection) {
        selection.body = [{
            type: 'TextualBody',
            purpose: 'tagging',
            value: newId
        }];

  // make sure to wait before saving!
        await anno.updateSelected(selection);
        anno.saveSelected();
    });

	anno.on("updateAnnotation", onUpdate);

    anno.on('clickAnnotation', function(annotation, element) {
        console.log(annotation) 
    });

}

function onCreate() {
    // img not loaded yet --> discard shp drawn on prev img and restore this ctxt's saved shps
    if (!imageReady) {
        anno.clearAnnotations();
        count = 0;
        checkAnno();
        return;
    }
    const annotations = anno.getAnnotations();
    $shpStore[$selectedID] = annotations
    $rowCheck = true;
}

function onUpdate() {
    if (!imageReady) return;
    const annotations = anno.getAnnotations();
    $shpStore[$selectedID] = annotations
}

$: if ($showImg) {
    console.log($jumpToImgPanel)
    if ($jumpToImgPanel === false) {
        resetView()

    }
}

function resetView() {
    imageReady = false;
    // drop half-drawn shps
    if (anno !== undefined) {
        anno.cancelSelected();
    }
    count = 0;
	if ($viewer !== undefined) {
        // OSD internal function bc OSD adds imgs strictly in request order
        // so one broken request blocks every img after it from loading --> this will drop any pending loads before you open a new img 
        if (typeof $viewer._cancelPendingImages === "function") {
            $viewer._cancelPendingImages();
        }
        startLoadWatch($showImg);
		$viewer.open({
            type: 'image',
            url: $showImg,
        });
        
		if (anno !== undefined) {
			anno.clearAnnotations();
		}

        console.log("SHOW IMG RS VIEW")
        console.log($showImg)

	}
	checkAnno()
}

function checkAnno() {
	if (Object.keys($shpStore).indexOf($selectedID) !== -1) {
		for (let i = 0; i < Object.keys($shpStore[$selectedID]).length; i++) {
			anno.addAnnotation($shpStore[$selectedID][i]);
            count += 1;

		}
	}
}

function select_annotation_tool() {
    if ($selectedShape === "rect") {
        anno.setDrawingTool('rect');
    } else if ($selectedShape === "polygon") {
        anno.setDrawingTool('polygon');
    } 
}

$:  if ($selectedShape !== "") {
        select_annotation_tool();
    }

$: if ($setImg === "") {
        $setImg = Object.entries($infoStore)[0][1][0].filename;
        $selectedID = Object.keys($infoStore)[0];
        $showImg = Object.entries($infoStore)[0][1][0].filepath;
    } else {
        let key;
        for (let i = 0; i < Object.values($infoStore).length; i++) {
            if (Object.values($infoStore)[i][0].filename === $setImg) {
                key = Object.keys($infoStore)[i];
            }
        }

        $selectedID = key;
        $showImg = $infoStore[$selectedID][0].filepath;

    }

let key;

function handleKeypress(event) {
    key = event.key;

    if (key === 'ArrowRight' || key === 'ArrowLeft') {
        let position = Object.values($infoStore).flat().findIndex(p => p.filename === $setImg);

        if (key === "ArrowLeft") {
            if (position !== 0) {
                position -= 1;
                $setImg = Object.values($infoStore).flat()[position].filename;
                console.log($setImg)
                $changingPicture = true;
            }
        } else if (key === "ArrowRight")  {
            if (position !== Object.values($infoStore).flat().length - 1) {
                position += 1;
                $setImg = Object.values($infoStore).flat()[position].filename;
                console.log($setImg)
                $changingPicture = true;
            }
        }

        if ($selectDisplay !== "image_panel") {
            $selectDisplay = "image_panel"
            $jumpToImgPanel = true;
        }
    }
    
    if (key === 'Backspace' && anno.getSelected() !== undefined) {
        const selected = anno.getSelected();

        var resultShp = $shpStore[$selectedID].find(obj => {
            return obj.id === selected.id
        })

        var resultArti = $infoStore[$selectedID][0].artifacts.find(obj => {
            return obj.arti_id === selected.body[0].value
        })
        
        anno.removeAnnotation(selected);

        const indexShp = $shpStore[$selectedID].indexOf(resultShp);
        if (indexShp > -1) {
            $shpStore[$selectedID].splice(indexShp, 1);
            $shpStore[$selectedID] = $shpStore[$selectedID];
        }

        const indexArti = $infoStore[$selectedID][0].artifacts.indexOf(resultArti);
        if (indexArti > -1) {
            $infoStore[$selectedID][0].artifacts.splice(indexArti, 1); 
            $infoStore[$selectedID][0].artifacts = $infoStore[$selectedID][0].artifacts;
        }

        count = 0

        for (let i = 0; i < $shpStore[$selectedID].length; i++) {
            $shpStore[$selectedID][i].body[0].value = "arti_" + count;
            $infoStore[$selectedID][0].artifacts[i].arti_id = "arti_" + count;
            count += 1;
        }
        anno.setAnnotations($shpStore[$selectedID]);  
    }		

}

</script>

<svelte:window on:keydown={handleKeypress}/>

<div id="image_panel" class="display_area_content" style="height: 75.7vh; width: 67vw; position: relative;">

    <div id='openseadragon' style="height: 75.7vh; width: 67vw;"></div>

    {#if loadError}
        <div class="load_error" role="alert">
            <span>{loadError}</span>
            <button on:click={() => (loadError = "")} title="Dismiss">✕</button>
        </div>
    {/if}

    {#if loading}
        <div class="loading_indicator" role="status" aria-live="polite">
            <span class="spinner" aria-hidden="true"></span>
            <span>Loading {loadingFile}…</span>
        </div>
    {/if}

</div>

<style>
.load_error {
    position: absolute;
    top: 0.5rem;
    left: 0.5rem;
    right: 0.5rem;
    z-index: 10;
    display: flex;
    gap: 0.75rem;
    align-items: flex-start;
    padding: 0.6rem 0.8rem;
    background: #fdecea;
    color: #611a15;
    border: 1px solid #f5c2bd;
    border-radius: 4px;
    font-size: 0.9rem;
}
.load_error span {
    flex: 1;
}
.load_error button {
    background: none;
    border: none;
    cursor: pointer;
    color: inherit;
    font-size: 1rem;
}
.loading_indicator {
    position: absolute;
    bottom: 0.75rem;
    left: 0.75rem;
    z-index: 10;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.3rem 0.7rem;
    background: rgba(0, 0, 0, 0.6);
    color: #fff;
    border-radius: 999px;
    font-size: 0.8rem;
    pointer-events: none;
}
.spinner {
    width: 0.8rem;
    height: 0.8rem;
    border: 2px solid rgba(255, 255, 255, 0.35);
    border-top-color: #fff;
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
}
@keyframes spin {
    to { transform: rotate(360deg); }
}
</style>
